## Apple Mac
- Open a terminal window, type `python --version` to verify python is installed correctly.  If not, you'll need to install python.  I recommend v3.7, but 3.6 will be okay.  If possible, use 32 bit since NLTK and PyEnchant are 32 bit.

- [PyLadies Blog](http://www.pyladies.com/blog/Get-Your-Mac-Ready-for-Python-Programming/) looks like a good resource to follow to get a Mac ready for Python programming, however, I'm not familiar with XCode (takes up 2 Gb) and VS Code may be a better lightweight option, so consider skipping Step 1 on PyLadies Blog.  If you decide to use XCode, check out [this](https://medium.com/sourleangchhean/using-xcode-to-execute-pythons-code-98be65c1ea8a).  Other steps on the blog to follow besides Homebrew and Python:
    - Install pip
    - Install VIRTUALENV
    - Install Git

## Windows 
  - Open a Command window, type `python --version`
  - Install Git tools
    - [GitHub Desktop](https://help.github.com/en/desktop/getting-started-with-github-desktop/installing-github-desktop)
    - Consider installing the Anaconda Distribution of Python 3.7.  If you have Python already installed, it may be possible to do what is needed without it.  It may be necessary to stick with the 32 bit version if you plan on using NLTK.
      - [MacOS](https://docs.anaconda.com/anaconda/install/mac-os/)
      - [Windows](http://docs.anaconda.com/anaconda/install/windows/)
    - [Git Tools](https://git-scm.com/download/win) (choose 64 bit version)
    - Make sure you have [pip](https://pip.pypa.io/en/stable/installing/)

Anaconda has partnered with Microsoft on VS Code and provides instructions for installing VS code after the Anaconda install.  The benefit will be integration with the the Terminal and easier code testing/debugging

- Install Visual Studio Code
    - [MacOS](https://code.visualstudio.com/docs/setup/mac)
    - [Windows](https://code.visualstudio.com/docs/setup/windows)
- Once your environment is set up, from a Terminal window:
    - Install [PySpellchecker](https://pypi.org/project/pyspellchecker/) - basic spell checking, simplest tool to demo your use cases.
    - Install PyEnchant - more complex to use but more advanced spell checking techniques
      - [Enchant](https://abiword.github.io/enchant/) - PyEnchant depends on this being installed first, requires building.
      - [PyEnchant](https://pypi.org/project/pyenchant/)


