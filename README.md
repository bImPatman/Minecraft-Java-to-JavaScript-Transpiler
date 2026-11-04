Disclaimer: This repository does not contain any copyrighted material, including Minecraft.

# Minecraft-Transpiler
This is a custom Minecraft to JS/WASM transpiler made with teavm.

Now, you may be thinking that this is just any other transpiler setup, such as eaglercraft.

Instead of rewriting all of the libraries that Minecraft depends on, this project instead focuses on reimplementing that natives.

The reason being that replicating the execution of the target library is difficult and complex.
Replicating a native changes the approach derastically, and might make this project a lot for feasable.

Even though this project is focused on creating web-based natives, it includes the functionality to re-create the libraries (bridges), natives (shims), and lets you patch everything from Minecraft to the libraries. Even then, if you want you can use this just for Minecraft modding (although that would be kind of overkill.)

# Current status:
rd-132211 can be decompiled, and then compiled and ran again. If you modify the code in /src/ then the effects take place on the compiled varient.

# Directory structure:
```
Javacraft/
├── Documentation/ (Contains documentation)
├── Run/ (Created when testing a patched jar)
├── out/ (Where all output files are stored)
├── Tools/
│   ├── Decompile.py (Decompiles Minecraft and all of its libraries)
│   ├── RunRaw.py (Used mostly for testing)
│   ├── Run.py (Run your Compiled binary)
│   └── Fetch.py (Fetches Minecraft and libraries)
├── src/
├── Downloads/
├── build.gradle
├── LICENSE
└── README.md
```

# How to do your first modification
1. Clone the repo!
2. Fetch Minecraft with ```python Tools/Fetch.py```
3. Choose a Minecraft version (For this I am using rd-132211 for simplicity)
4. Decompile it! ```python Tools/Decompile.py``` This will decompile Minecraft for modding and its libraries for referance
5. Change things. You can either change the code in /src/main/java/ or create a copy of the .java file with wanted modifications in the /src/main/java/patches/ at the relative path.
6. Compile use ```gradle build``` (I don't know if the gradle wrapper works yet so you probably need to install gradle)
7. Run! ```python Tools/Run.py``` If all went well, a modded Minecraft client will pop up!

# Pull Requests are welcome!