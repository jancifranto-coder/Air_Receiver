AirReceiver for Windows
======================
Air Screen Mirroring Receiver 1.7.41.0 (x86), originally by Yan Liu


!!! DOWNLOAD FROM THE RELEASES TAB THERE WILL BE THE NEW VERSIONS !!!


Install
-------
1. Run AirReceiver-Setup.exe. Use Windows 11 or Windows 10 version 2004
   or later. The installer includes the app package and desktop launcher.
2. If prompted, approve adding the included public signing certificate.
   This step requires administrator approval. Developer Mode is not required.
3. Open the desktop shortcut "Spustiť AirReceiver" (Start AirReceiver).
   The launcher, diagnostics, and other setup files are stored in
   %LOCALAPPDATA%\AirReceiver.

Mirror your iPhone or iPad
-------------------------
Connect the phone or tablet and the PC to the same home network. The PC can
use Ethernet. Keep AirReceiver open, then select Control Center >
Screen Mirroring on the iPhone or iPad and choose the PC.

Troubleshooting
---------------
- If the PC is missing or the connection fails, run
  AirReceiver-Diagnostika.exe from %LOCALAPPDATA%\AirReceiver. It checks
  whether the receiver is running and saves AirReceiver-diagnostika.txt
  to the desktop. On a trusted home network with the Windows network
  profile set to Private, it can also offer to allow AirReceiver through
  the firewall for devices on the local subnet.
- If setup reports a missing dependency, install the named Microsoft
  framework for x86, even on a 64-bit PC. Setup does not include these
  frameworks. The required minimum versions are listed below.

  Microsoft.UI.Xaml.2.7                 7.2109.13004.0
  Microsoft.NET.Native.Framework.2.2    2.2.29512.0
  Microsoft.NET.Native.Runtime.2.2      2.2.28604.0
  Microsoft.VCLibs.140.00               14.0.30704.0

Distribution
------------
This is a repackaged copy of Air Screen Mirroring Receiver. 
