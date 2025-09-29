using Common;
using System;
using System.Collections.Generic;
using System.Threading;

namespace ProcessingModule
{
    /// <summary>
    /// Class containing logic for automated work.
    /// </summary>
    public class AutomationManager : IAutomationManager, IDisposable
	{
		private Thread automationWorker;
        private AutoResetEvent automationTrigger;
        private IStorage storage;
		private IProcessingManager processingManager;
		private int delayBetweenCommands;
        private IConfiguration configuration;
        private bool stopRequested = false;

        public AutomationManager(IStorage storage, IProcessingManager processingManager, AutoResetEvent automationTrigger, IConfiguration configuration)
		{
			this.storage = storage;
			this.processingManager = processingManager;
            this.configuration = configuration;
            this.automationTrigger = automationTrigger;
        }

		private void InitializeAndStartThreads()
		{
			InitializeAutomationWorkerThread();
			StartAutomationWorkerThread();
		}

		private void InitializeAutomationWorkerThread()
		{
			automationWorker = new Thread(AutomationWorker_DoWork);
			automationWorker.Name = "Automation Thread";
		}

		private void StartAutomationWorkerThread()
		{
			automationWorker.Start();
		}

		private void AutomationWorker_DoWork()
		{
            EGUConverter eguConverter = new EGUConverter();
            PointIdentifier pidBattery = new PointIdentifier(PointType.ANALOG_OUTPUT, 2000);
            PointIdentifier pidT1 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 1000);
            PointIdentifier pidT2 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 1001);
            PointIdentifier pidT3 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 1002);
            PointIdentifier pidT4 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 1003);
            PointIdentifier pidI1 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 3000);
            PointIdentifier pidI2 = new PointIdentifier(PointType.DIGITAL_OUTPUT, 3001);

            List<PointIdentifier> all = new List<PointIdentifier> { pidBattery, pidT1, pidT2, pidT3, pidT4, pidI1, pidI2 };

            while (!stopRequested)
            {
                automationTrigger.WaitOne();
                var pts = storage.GetPoints(all);
                if (pts.Count != 7) continue;

                var battery = pts[0] as IAnalogPoint; // raw stored but we use EGU
                var usb1 = pts[1] as IDigitalPoint;
                var usb2 = pts[2] as IDigitalPoint;
                var usb3 = pts[3] as IDigitalPoint;
                var outlet = pts[4] as IDigitalPoint; // T4
                var supply1 = pts[5] as IDigitalPoint; // I1 (2%/s)
                var supply2 = pts[6] as IDigitalPoint; // I2 (3%/s)

                if (battery == null) continue;
                IConfigItem cfg = battery.ConfigItem;

                // Work with EGU value to apply logic
                double capEGU = battery.EguValue;
                double discharge = 0;
                if (usb1.State == DState.ON) discharge += 1;
                if (usb2.State == DState.ON) discharge += 1;
                if (usb3.State == DState.ON) discharge += 1;
                if (outlet.State == DState.ON) discharge += 3;

                double charge = 0;
                if (supply1.State == DState.ON) charge += 2;
                if (supply2.State == DState.ON) charge += 3;

                // Enforce mutual exclusion of supplies: if both ON, keep faster (I2) and turn off I1
                if (supply1.State == DState.ON && supply2.State == DState.ON)
                {
                    processingManager.ExecuteWriteCommand(supply1.ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, pidI1.Address, 0);
                }

                // Apply net effect
                capEGU += charge;
                capEGU -= discharge;

                // Low alarm behavior: if below LowLimit -> ensure T4 OFF and I2 ON
                bool lowAlarm = capEGU < cfg.LowLimit;
                if (lowAlarm)
                {
                    if (outlet.State == DState.ON)
                    {
                        processingManager.ExecuteWriteCommand(outlet.ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, pidT4.Address, 0);
                    }
                    if (supply2.State == DState.OFF)
                    {
                        processingManager.ExecuteWriteCommand(supply2.ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, pidI2.Address, 1);
                    }
                }

                // Clamp
                if (capEGU < cfg.EGU_Min) capEGU = cfg.EGU_Min;
                if (capEGU > cfg.EGU_Max) capEGU = cfg.EGU_Max;

                // If reached max -> turn off active supply(s)
                if (Math.Abs(capEGU - cfg.EGU_Max) < 0.0001)
                {
                    if (supply1.State == DState.ON)
                        processingManager.ExecuteWriteCommand(supply1.ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, pidI1.Address, 0);
                    if (supply2.State == DState.ON)
                        processingManager.ExecuteWriteCommand(supply2.ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, pidI2.Address, 0);
                }

                // Write back battery (convert EGU->raw handled in processing manager)
                processingManager.ExecuteWriteCommand(cfg, configuration.GetTransactionId(), configuration.UnitAddress, pidBattery.Address, (int)capEGU);

                // Delay between automation cycles (seconds already signaled per second by trigger, we just wait extra if needed)
                for (int ms = 0; ms < delayBetweenCommands; ms += 1000)
                {
                    if (stopRequested) break;
                    automationTrigger.WaitOne();
                }
            }
        }

		#region IDisposable Support
		private bool disposedValue = false;

		protected virtual void Dispose(bool disposing)
		{
			if (!disposedValue)
			{
				if (disposing)
				{
					stopRequested = true;
				}
				disposedValue = true;
			}
		}

		public void Dispose()
		{
			Dispose(true);
		}

        public void Start(int delayBetweenCommands)
		{
			this.delayBetweenCommands = delayBetweenCommands * 1000;
            InitializeAndStartThreads();
		}

        public void Stop()
		{
			stopRequested = true;
			Dispose();
		}
		#endregion
	}
}
