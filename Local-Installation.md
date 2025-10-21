# 🚀 Local Installation

1.  **⬇️ Download the Installer:**
    *   Download the [install.py file](https://github.com/whiteout-project/install/blob/main/install.py)
    *   Place it in a new directory where you want to run the bot

    *Alternatively, if you run on Windows, you could download and run ikketim's [batch script](https://github.com/whiteout-project/install/blob/main/windowsAutoRun.bat) instead.
    Just double-click that and follow the prompts to get set up.*

2.  **▶️ Start the Installer:**
    *   Open a terminal or command prompt **in the new directory you created where install.py is located**.
    *   Run `python install.py` to install the bot. This should automatically pull main.py and all other files into the directory.

3.  **🤖 Start the Bot:**
    *   In your terminal or command prompt **in the same directory you created**, run `python main.py` to start the bot.
    *   When prompted for a Discord bot token, enter your bot token. The bot should now initialize and connect to Discord.

# 🚩 Optional Flags

The bot has many custom flags you can add to the startup command, refer to [this list](https://github.com/whiteout-project/bot/wiki/Optional-Flags) to use them correctly.

# ⚠️ Known Issues

If you run your bot on Windows, there is a known issue with onnxruntime + an outdated Visual C++ library. To overcome this, install [the latest version of Visual C++](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) in both 32-bit and 64-bit variants, and then run `main.py` again.