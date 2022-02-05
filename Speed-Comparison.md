# Post NewtTest speed results here.

# Introduction

This is a page to collect speed test results.  Please post in this format:

<table>
  <tr><td>OS Platform</td><td>CPU Type / Speed</td><td>System RAM</td><td>Einstein command line</td><td>Loop iter. (avg /10)</td><td>Your Name</td><td>Notes and Einstein version (date)</td></tr>
</table>

Remarks:
  - The ticks test always gives 65 on Einstein and 60 on regular Newtons (and more on accelerated Newtons). This is because the timer emulation is different on Einstein, as emulating the exact tick beats is expensive.
  - The loop iteration test is a test of the NewtonScript speed, which is not extremely accurate because the AppWorld (where the NewtonScript interpreters runs) is only one of the threads running on NewtonOS. It is not an accurate measure of the CPU speed, but it's a good way to measure the progress on the Einstein emulator.


# Results

<table>
  <tr><td><b>OS Platform</b></td><td><b>CPU Type / Speed</b></td><td><b>System RAM</b></td><td><b>Einstein command line</b></td><td><b>Loop iter. (avg /10)</b></td><td><b>Your Name</b></td><td><b>Notes</b></td></tr>
  <tr><td>macOS Monterey</td><td>Apple M1 Max</td><td>64GB</td><td>einstein</td><td>104980</td><td>Matthias Melcher</td><td>2022.4.17, Generic JIT</td></tr>
  <tr><td>OS X Snow Leopard</td><td>2.66GHz Core i7</td><td>8GB</td><td>einstein</td><td>13550</td><td>Matthias Melcher</td><td>2010.1, Generic JIT</td></tr>
  <tr><td>OS X Snow Leopard</td><td>2.33GHz Core 2 Duo</td><td>3GB</td><td>einstein</td><td>9210</td><td>Matthias Melcher</td><td>2010.1, Generic JIT</td></tr>
  <tr><td>Mac OS X 10.4.10</td><td>Core 2 Duo 2.4 GHz</td><td>4 GB</td><td>Einstein.app</td><td>7466</td><td>Steven Frank</td></tr>
  <tr><td>MacOS X 10.4.10 (Intel)</td><td>iMac 1.83 GHz Intel Core Duo</td><td>512 MB</td><td>Einstein.app</td><td>6698</td><td>Paul Guyot</td><td>2007.7 release, Generic JIT</td></tr>
  <tr><td>macbook</td><td>2Gz Intel Core Duo</td><td>2GB</td><td>./einstein -m 737041 -l log .</td><td>6108</td><td>Andy Diller</td></tr>
  <tr><td>Fedora Core 5</td><td>Pentium 4 HT 3.0GHz</td><td>1.25GB</td><td>einstein</td><td>5221</td><td>Victor Rehorst</td><td>20070710 version, Generic JIT</td></tr>
  <tr><td>WindowsXP</td><td>Pentium 4 HT (3.0GHz)</td><td>1GB</td><td>einstein</td><td>5188</td><td>Matthias Melcher</td><td>2007.7.4, Generic JIT</td></tr>
  <tr><td>Mac OS X 10.5.8</td><td>Intel Core 2 Duo 3.33 GHz</td><td>2GB</td><td>Einstein.app</td><td>3989</td><td>Vladislav Korotnev</td></tr>
  <tr><td>Fedora Core 7</td><td>Celeron M 360 (1.4GHz)</td><td>480 MB</td><td>einstein</td><td>3119</td><td>Victor Rehorst</td><td>20070710 version, Generic JIT</td></tr>
  <tr><td>Samsung Galaxy Note</td><td>??</td><td>??</td><td>Android Einstein</td><td>1500</td><td>Matthias Melcher</td><td>Dec 8th 2011 SVN</td></tr>
  <tr><td>Samsung Galaxy Tab</td><td>??</td><td>??</td><td>Android Einstein</td><td>1300</td><td>Matthias Melcher</td><td>Mar 13th 2011 SVN</td></tr>
  <tr><td>iPhone 3GS</td><td>A4 (ARM6) 1GHz</td><td>256 MB</td><td>iEinstein</td><td>1200</td><td>Matthias Melcher</td><td>Sep 15th 2010 SVN</td></tr>
  <tr><td>Pepper Linux (Fedora Core 4)</td><td>AMD Geode LX 500MHz</td><td>1GB</td><td>einstein --width=600 --height=400</td><td>756</td><td>Victor Rehorst</td><td>20070710 version, Generic JIT</td></tr>
</table>