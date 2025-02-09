According to reports, [4.1.4 seems to be the last version that still works on 64-bit Windows 7 without following workaround](https://github.com/tangobattle/tango/releases/v4.1.4). But if you want to use 4.1.5, you may want to read this.

Here are requirements for running Tango or Trill on Windows 7:

- Windows 7 must have Service Pack 1 installed.
- [Have latest security updates installed](https://update7.simplix.info).


# Procedure
1. Download and extract the API-MS-WIN-CORE-WINRT package above. This was extracted from Windows 8.
[API-MS-WIN-CORE-WINRT.zip](https://github.com/user-attachments/files/18723266/API-MS-WIN-CORE-WINRT.zip)

For 32-Bit Windows 7, you should place the DLL file to:
- `x86\api-ms-core-winrt-l1.1.0.dll` -> `C:\Windows\System32`

For 64-bit Windows 7, you should place the DLL files to:
- `x64\api-ms-core-winrt-l1.1.0.dll` -> `C:\Windows\System32`
- `x86\api-ms-core-winrt-l1.1.0.dll` -> `C:\Windows\SysWOW64`

2. Install [VxKex](https://github.com/i486/VxKex/releases).

3. Install Tango or Trill based on your system architecture, and click OK on the error message.

4. Right click on installed Tango or Trill shortcut, choose "Open File Location", then right click on tango.exe and choose Properties. 

5. Go to VxKex tab, and check "Enable VxKex for this program", then click OK. Note you can't do this on the shortcut directly.

![image](https://github.com/user-attachments/assets/faeffb80-f0d9-4b42-b118-419cfb04dfd5)

6. Now you can run Tango or Trill properly.

![Windows 7 x64-2025-02-09-13-34-01](https://github.com/user-attachments/assets/5994100f-8d74-4f71-b6cf-53834c827db7)

