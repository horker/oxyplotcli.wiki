[![Scatter Series](https://github.com/horkerps/oxyplotcli/wiki/images/scatter.png)](https://github.com/horkerps/oxyplotcli/wiki/images/scatter.png)

```PowerShell
Set-OxyDefaultStyle ggplot

$diamonds = Import-Csv datasets\diamonds.csv
$diamonds | oxyscat -XName carat -YName price -GroupName clarity | Show-OxyPlot
```

(The dataset `datasets\diamonds.csv` is located in the module installation folder.)
