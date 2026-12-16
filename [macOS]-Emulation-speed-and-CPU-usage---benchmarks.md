> **Historical benchmarks.** These measurements cover early versions of CEmu on an Intel Mac running macOS 10.14. For current build instructions, see [Building CEmu](https://github.com/CE-Programming/CEmu/wiki/Building-CEmu).

So, I've been comparing versions and builds, with various toolchains and Qt versions too.
Tests were done on macOS 10.14 on a 6-core i7-8850H with 16 GB of RAM... results are _odd_.

I'm running releases builds with the following settings: unthrottled speed, no frame-skipping, 2 docks only (LCD and settings) at minimum window size (ROM: 83PCE 5.3.1 / 5.3.1.)
For emulation speed % and wait a few seconds to average the value after the calculator has finished booting (home screen, blinking cursor).

_Note: I'm writing "v1.2-dev" as 6c7b5e0 right now, which is the current master._

<table>
<thead>
<tr>
<th rowspan=2>CEmu</th>
<th rowspan=2>Qt</th>
<th rowspan=2>Toolchain<br>
/ SDK</th>
<th colspan=2>Emul. speed %</th>
<th colspan=3>CPU usage %</th>
</tr>
<tr>
<th>No SPI</th>
<th>SPI</th>
<th>No SPI</th>
<th>SPI</th>
<th>SPI, throttled 100%</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan=4>v1.1.1</td>
<td rowspan=2>5.11.1</td>
<td>10.13 X9</td>
<td>5200</td>
<td>1100</td>
<td>109</td>
<td>111</td>
<td>33</td>
</tr>
<tr>
<td>10.14 X10</td>
<td>1700</td>
<td>900</td>
<td>188</td>
<td>196</td>
<td>86</td>
</tr>
<tr>
<td rowspan=2>5.12.0</td>
<td>10.13 X9</td>
<td>4800</td>
<td>1000</td>
<td>110</td>
<td>113</td>
<td>41</td>
</tr>
<tr>
<td>10.14 X10</td>
<td>2800</td>
<td>900</td>
<td>194</td>
<td>198</td>
<td>72</td>
</tr>
<tr>
<td rowspan=5>v1.2-dev</td>
<td rowspan=2>5.11.1</td>
<td>10.13 X9</td>
<td>5000</td>
<td>1000</td>
<td>109</td>
<td>111</td>
<td>41</td>
</tr>
<tr>
<td>10.14 X10</td>
<td>1800</td>
<td>900</td>
<td>189</td>
<td>198</td>
<td>75</td>
</tr>
<tr>
<td rowspan=3>5.12.0</td>
<td>10.13 X9</td>
<td>5000</td>
<td>1000</td>
<td>109</td>
<td>110</td>
<td>37</td>
</tr>
<tr>
<td>10.14 X9</td>
<td>5000</td>
<td>1000</td>
<td>105</td>
<td>107</td>
<td>34</td>
</tr>
<tr>
<td>10.14 X10</td>
<td>2500</td>
<td>900</td>
<td>199</td>
<td>194</td>
<td>74</td>
</tr>
<tr>
<td>v1.2-dev<br>
de46d93</td>
<td>5.12.2</td>
<td>10.13 X10.2</td>
<td>5000</td>
<td>1000</td>
<td>106</td>
<td>108</td>
<td>34</td>
</tr>
</tbody>
</table>

What the hell happened with the 10.14 SDK... ?

Note that I can still repro the slowness issues on XCode 10.2, 10.14 toolchain, and Qt 5.12.2.
But good with XCode 10.2, 10.13 toolchain, and Qt 5.12.2.