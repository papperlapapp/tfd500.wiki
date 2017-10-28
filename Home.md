# Serial Protocol

Thanks to Vincenz Dreger for reverse engineering and sending me the protocol.

The serial interface parameters are 115200,8N1. The protocol is simple: the PC sends a command sequence to the logger and the logger answers with an appropriate message. All data transfers are in ASCII format with the exception of the actual data points, which are in binary format.

The command sequences are case sensitive. Commands themselves are single characters and — depending on the command — may be followed by parameters. All parameters must be specified immediately after the command (no space between command and parameter, but there may be spaced between individual parameters). The response always starts with repeating the command character, eventually followed by the actual value of the response. The protocol does not use a start or stop byte.

The data logger can be read out during a recording but configuration can only be changed when the recording was stopped.

## Known query command sequences

<table>
<tr><td>Command:</td><td>v</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>v<Major.Minor.Revision>&lt;cr&gt;&lt;lf&gt;</td></tr>
<tr><td>Example:</td><td> v1.0.005 </td></tr>
<tr><td>Description:</td><td>Get version number as a string. </td></tr>
</table>

<table>
<tr><td>Command:</td><td>a</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>a&lt;value&gt;</td></tr>
<tr><td>Example:</td><td>a0</td></tr>
<tr><td>Description:</td><td>Check whether or not the logger is currently recording. &lt;value&gt; is either 0 (not recording) or 1 (recording in progress)</td></tr>
</table>

<table>
<tr><td>Command:</td><td>o</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>oC&lt;value&gt; I&lt;value&gt; T&lt;dd.mm.yy&gt; &lt;HH:MM:SS&gt;</td></tr>
<tr><td>Example:</td><td>oC1 I2 T20.07.15 12:34:56</td></tr>
<tr><td>Description:</td><td>C=recording mode (0: Temp, 1: Temp+Humidity); I=recording interval (0: 10sec, 1: 1min, 2: 5min); T=Current date (day.month.year) and current time (hour:minutes:seconds)</td></tr>
</table>

<table>
<tr><td>Command:</td><td>d</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>d&lt;numrecords&gt; &lt;dd.mm.yy&gt; &lt;HH:MM:SS&gt;</td></tr>
<tr><td>Example:</td><td>d000010 20.07.15 11:44:56</td></tr>
<tr><td>Description:</td><td>Get number of records and start date/time. &lt;numrecords&gt; is a 6-digit number with leading zeroes. During recording, the record number changes only when a complete data block (256 bytes) has been written to the flash memory.</td></tr>
</table>

<table>
<tr><td>Command:</td><td>F</td></tr>
<tr><td>Parameters:</td><td>&lt;recordnum&gt;</td></tr>
<tr><td>Response:</td><td>F&lt;thi tlo ... (256 Bytes)&gt; or F&lt;thi tlo hum ...(256 Bytes)&gt;</td></tr>
<tr><td>Example:</td><td>F0000</td></tr>
<tr><td>Description:</td><td>Read a binary data block of 256 bytes from flash memory. Parameter is the 4-digit record number (with leading zeroes) to read. Block counting starts at zero (i.e. 0000). Depending on the logging mode, either two or three bytes per data point will be sent. The temperature values are to be interpreted as 16bit values (MSB first) with 1/10&deg;C unit. The humidity value can be taken directly. Because the protocol is block oriented, the data record may contain more data points than available. These excess points have to be ignored. In addition, for data blocks containing humidity values, only the first 255 bytes are used.</td></tr>
</table>

In addition to the above query commands, there’s another method to read the data records: if you send an “S” character, the logger immediately starts printing data records (as text using “OpenFormat”) until either the end or you send an “E” character. The following is an example output:

    $N$;TFD500: 0xD762D0175B4F0F30
    $I$;10000
    $C$;Temperatur[°C,T];rel. Huminity[%];abs. Huminity[g/m^3];Dew Point[°C,DP]
    $+28.6; 50;+14.05;17.2
    $+28.7; 50;+14.12;17.2
    $+28.6; 50;+14.05;17.2
    $+28.7; 50;+14.12;17.2
    $+28.7; 51;+14.41;17.6
    $+28.7; 50;+14.12;17.2
    $+28.7; 50;+14.12;17.2

And yes, the output contains spelling errors (at least for firmware revision 01.00.05).

As far as I know, LogView can be used to read this format. The python script does not use it (but it can also calculate approximate values for absolute humidity and the dew point).

## Known configure command sequences

<table>
<tr><td>Command:</td><td>T</td></tr>
<tr><td>Parameters:</td><td>dd.mm.yy HH:MM:SS</td></tr>
<tr><td>Response:</td><td>T</td></tr>
<tr><td>Example:</td><td>T20.07.15 12:34:56</td></tr>
<tr><td>Description:</td><td>Set the internal realtime clock.</td></tr>
</table>

<table>
<tr><td>Command:</td><td>C</td></tr>
<tr><td>Parameters:</td><td>&lt;mode&gt;</td></tr>
<tr><td>Response:</td><td>C</td></tr>
<tr><td>Example:</td><td>C1</td></tr>
<tr><td>Description:</td><td>Set the recording mode. 0 = temperature only, 1 = temperature and humidity</td></tr>
</table>

<table>
<tr><td>Command:</td><td>I</td></tr>
<tr><td>Parameters:</td><td>0 = 10 seconds interval, 1 = 1 minute interval, 2 = 5 minutes interval</td></tr>
<tr><td>Response:</td><td>I</td></tr>
<tr><td>Example:</td><td>I0</td></tr>
<tr><td>Description:</td><td>Set the recording interval.</td></tr>
</table>

<table>
<tr><td>Command:</td><td>R</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>R</td></tr>
<tr><td>Example:</td><td>R</td></tr>
<tr><td>Description:</td><td>Clear the flash memory. Apart from the data record, this - unfortunately - also resets the internal clock and deletes the last used configuration.</td></tr>
</table>

<table>
<tr><td>Command:</td><td>X</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>X</td></tr>
<tr><td>Example:</td><td>X</td></tr>
<tr><td>Description:</td><td>Factory reset. Restore all factory defaults, set clock to 01.01.00 00:00:00 and reboot.</td></tr>
</table>

<table>
<tr><td>Command:</td><td>!</td></tr>
<tr><td>Parameters:</td><td>&lt;none&gt;</td></tr>
<tr><td>Response:</td><td>&nbsp;</td></tr>
<tr><td>Example:</td><td>!</td></tr>
<tr><td>Description:</td><td>Upon receiving this command, the logger enters bootloader mode.</td></tr>
</table>
