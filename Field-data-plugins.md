There are quite a few field data plugins available for bringing in your organization's field visit data into AQUARIUS Time Series.

This page provides links to each of the known public plugins.

Running the `Install-AquariusTimeSeriesPlugins` Powershell cmdlet on your AQTS app server will install most of the commonly used plugins.

You can also download and install newer versions of plugins as bug fixes or new functionality becomes available. Some plugins have a "version compatibility matrix", so be sure to check that your AQTS app server is capable of running your desired plugins. (If you are running the latest version of AQTS, then that answer will always be "yes").

Integrators are also able to write their own field data plugins or contract the Aquatic Informatics Professional Services team to write a plugin to fit your specific format.

| Plugin | Description |
|---|---|
| [TabularCsv](https://github.com/AquaticInformatics/tabular-field-data-plugin#tabular-csv-field-data-plugin) | This is a highly configurable plugin for importing almost any field visit data from a CSV file.<br/><br/>- See the extensive [wiki documention](https://github.com/AquaticInformatics/tabular-field-data-plugin/wiki) for details.<br/>- See the [online "Test Drive" sandbox](https://aquaticinformatics.github.io/tabular-field-data-plugin/test-drive/) for quickly trying out various configurations. |
| [FlowTracker2](https://github.com/AquaticInformatics/flowtracker2-field-data-plugin) | Import discharge measurements from SonTek FlowTracker2 devices. |
| [USGS QRev](https://github.com/AquaticInformatics/qrev-field-data-plugin) | Import discharge summary XML measurements from USGS QREV software. |
| [Ott QReview](https://github.com/AquaticInformatics/ott-qreview-field-data-plugin) | Import ADCP discharge summary measurements from OTT QReview software. |
| [SxSPro](https://github.com/AquaticInformatics/sxs-pro-field-data-plugin) | Import discharge summary measurments from Teledyne SxS Pro software. |
| [AquaCalc5000](https://github.com/AquaticInformatics/aquacalc-5000-field-data-plugin) | Import discharge summary measurements from older AquaCalc 5000 CSV files. |
| [eHSN](https://github.com/AquaticInformatics/ehsn-field-data-plugin) | Import eHSN (electronic Hydrometric Station Notes) files from Water Survey Canada. Some Canadian provinces or regional organizations may want to use this plugin if they are sharing data with the national agency. |
| [CrossSection](https://github.com/AquaticInformatics/cross-section-field-data-plugin) | Import cross section survey measurements from CSV. |
| [JsonFieldData](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/JsonFieldData#json-field-data-plugin) | This plugin accepts a JSON document describing all the field visit data to import. |
| [MultiFile](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/MultiFile#multifile-field-data-plugin) | The `MultiFile` plugin is a "meta" plugin. It accepts ZIP files of data to be parsed by other installed plugins and dispatches the import operations to the other installed plugins as appropriate. |
| [StageDischargeReadings](https://github.com/AquaticInformatics/stage-discharge-readings-field-data-plugin) | This plugin is obsolete, since the TabularCSV plugin provides the same functionality and more. But it still works as specified and your can continue using it if it perfectly matches your needs. |
