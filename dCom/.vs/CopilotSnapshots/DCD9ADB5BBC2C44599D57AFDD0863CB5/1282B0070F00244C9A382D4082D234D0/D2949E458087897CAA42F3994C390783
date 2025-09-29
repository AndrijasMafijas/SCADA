using Common;
using System;

namespace dCom.ViewModel
{
    internal class DigitalOutput : DigitalBase
	{

		public DigitalOutput(IConfigItem c, IProcessingManager processingManager, IStateUpdater stateUpdater, IConfiguration configuration, int i)
			: base(c, processingManager, stateUpdater, configuration, i)
		{
		}

		protected override bool WriteCommand_CanExecute(object obj)
		{
            if (CommandedValue < 0 || CommandedValue > 1) return false;
            // Gating logic: if this is one of T1-T4 and battery below low limit, disallow turning ON
            // Battery point assumed at analog output address 2000
            if (ConfigItem.RegistryType == PointType.DIGITAL_OUTPUT && CommandedValue == 1)
            {
                if (address >= 1000 && address <= 1003) // T1-T4 range
                {
                    // Try to get battery point (2000 AO)
                    var batteryId = new PointIdentifier(PointType.ANALOG_OUTPUT, 2000);
                    var points = (processingManager as IStorage)?.GetPoints(new System.Collections.Generic.List<PointIdentifier> { batteryId });
                    if (points != null && points.Count == 1)
                    {
                        var battery = points[0] as IAnalogPoint;
                        if (battery != null && battery.EguValue <= battery.ConfigItem.LowLimit)
                        {
                            return false; // below or equal LowAlarm
                        }
                    }
                }
            }
            return true;
		}

        protected override void WriteCommand_Execute(object obj)
        {
            try
            {
                this.processingManager.ExecuteWriteCommand(ConfigItem, configuration.GetTransactionId(), configuration.UnitAddress, address, (int)CommandedValue);
            }
            catch (Exception ex)
            {
                string message = $"{ex.TargetSite.ReflectedType.Name}.{ex.TargetSite.Name}: {ex.Message}";
                this.stateUpdater.LogMessage(message);
            }
        }
    }
}