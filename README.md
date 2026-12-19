MPSV GMS-273 - Server Launcher (.JAR)

-------------------------------------



I threw together this small C++ launcher (Win32 API) so I wouldn't have to keep

opening a Windows terminal or messing with .bat files every time I wanted to

start or stop the server. The goal is pretty straightforward: keep the live

log in front of you, have clear start/stop buttons, and make sure the Java

process actually shuts down cleanly instead of hanging in the background.



What it does

- Runs the .jar file through java.exe without spawning an extra black console window.

- Redirects all server output (stdout and stderr) right into the window.

- Clean shutdown button: sends the "stop" command first and gives it a few

  seconds to save and exit. If it hangs, it kills the process tree using a

  Windows Job Object so nothing gets left behind.

- Clear log button for when the output gets too cluttered.



Before you compile

Open "server_launcher.cpp" and tweak these lines near the top to match your setup:



  JAVA_EXE_PATH = path to your java.exe (e.g., JDK 21 or Azul Zulu 23)

  JAR_FILE_PATH = name or full path to your server.jar

  WORKING_DIR   = folder where the server should run from

  JVM_ARGS      = RAM and flags you want to pass (e.g., -Xms2G -Xmx4G)



How to compile

Using Visual Studio (Developer Command Prompt):

  cl /std:c++17 /O2 /EHsc server_launcher.cpp /link /SUBSYSTEM:WINDOWS user32.lib gdi32.lib comctl32.lib



Using MinGW-w64:

  g++ -std=c++17 -O2 -mwindows server_launcher.cpp -o server_launcher.exe -lcomctl32



Quick notes

- If hitting "START" says it couldn't launch java.exe, it's almost always a typo

  in the path or your JDK isn't in your system PATH.

- For the clean shutdown to work properly, your .jar server needs to accept the

  "stop" command via standard input. If it uses something else, just swap it out

  inside StopServer().

- Closing the launcher window while the server is still running will automatically

  try to shut the server down first.



Things to add later

- An input box to send live commands to the server without editing the code.

- File pickers to browse for the .jar and java.exe right from the UI.

- Saving the last used setup to an .ini file.



---

Feel free to tweak or build on top of it—everything is in a single source file

so it's easy to mess with.
