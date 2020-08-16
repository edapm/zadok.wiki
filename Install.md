From v0.5, we are only providing binaries for major releases. Please follow the instructions below on how to compile the source code if you want to make the binaries.

---
1. Download the source code for the latest [release](https://github.com/forgenst/zadok/releases), and extract it.

2. Make sure you have Python 3 installed (Get it from [here](https://www.python.org/downloads/))

3. Install PyInstaller with <kbd>pip install pyinstaller</kbd>

4. Go to the extracted folder containing the source code in the terminal, with <kbd>cd [directory]<kbd>

5. Run this command: <kbd>pyinstaller --onefile --icon=zadok.ico zadok.py<kbd>

6. Open the folder, and go to "dist".

7. Run the program!

---
*If you're on Windows, you can do this extra step to install the program:*

8. Download [Inno Setup](https://jrsoftware.org/download.php/is.exe)

9. Open the script provided in the source code, and replace the file paths with the ones you want.

  (NB: You need to replace the Source files, i.e. the executable you just generated and the file **PATH**, which are required to run the program. You can add the icon and license if you wish, otherwise, comment out that line with a <kbd>;</kbd>)

10. Open the **Inno Setup Compiler**, and navigate to the script file.

11. Run the script, and then run the setup file.
