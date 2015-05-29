# Memory Map: ROM

see also: [[Memory Map]]

The Newton ROM is devided into two major parts. The first part is the code that is executed at startup and during run time. The second part is a "ROM Extension". NewtonOS supports multiple ROM Extensions that contain all kinds of data.

An optional ROM extension can be placed at 8MB. Einstein uses this REx to replace the original NewtonOS drives with Einstein specific drivers that call native code to do their business.

<table>
<tr><td>0x00000000 to 0x007FFFFF</td><td></td></tr>
<tr><td>0x00000000<br>8 MB<br>0x0071FC48</td><td>NewtonOS (See [[Mem MapROMOS]])</td></tr>
<tr><td>0x0071FC4C<br>900 KB<br>0x007FB810</td><td>ROM Extension (REx)</td></tr>
<tr><td>0x007FB814<br>4 MB<br>0x007FFFFF</td><td>(empty)</td></tr>
</table>