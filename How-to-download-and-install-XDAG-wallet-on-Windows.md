
# XDAG Wallets how-to for Windows

<details><summary>2018/4/11 Updated</summary>
2018/4/5 Published<br>
</details><br>

Quick links:
1. [GUI](#gui)
2. [CLI](#cli)

<a href="gui"></a>
## GUI

### 1. Go to the download section on the official site [xdag.io](http://xdag.io/index.html#wallet)

![Wallet Downloads](https://i.imgur.com/BEPQcbL.png)

### 2. Download the zip archive of your choice:

**64 bit wallet** for 64 bit Windows Console and GUI executables (x64)

**32 bit wallet** for 32 bit Windows Console and GUI executables (x86)

**Source** if you want to build the software from source using MS Visual Studio.

### 3. Unpack the archive in any folder of your choice on your PC.

### 4. Run xdagwallet.exe for GUI version. If you wish to use CLI version, please scroll down to [CLI version](#cli)  

![Xdagwallet Executable](https://i.imgur.com/ucaWYNm.png)

###  5. Paste the address of your favorite pool in the corresponding box (Pool: poolip:port)and then click the **Connect** button.

![Pool input](https://i.imgur.com/t6bOVZ8.png)

### 6. Set a password   
After clicking the **Connect** button, the wallet will ask you to set up a password, and a confirmation of it. You can let the password be blank at your own risk. Save this password in a secure location. If you lose the password, you will not be able to access your funds.  

![Password1](https://i.imgur.com/jJrZxhl.png)
![Password2](https://i.imgur.com/OF2x0Of.png)

### 7. Set random key  
After you have setup your password, you will be asked to enter a random character sequence. It is recommended to choose a truly random or pseudo-random sequence.

![RandomKey](https://i.imgur.com/LzpN7NC.png)

The entered characters will be used to generate random keys. After that, the program will create the file dnet_key.dat with a random key for the RSA algorithm of the transport layer within a few minutes. In addition, the file dnet_key.dat will be used to generate random data after each subsequent start of the program. The program will also create the wallet.dat file with private keys for the ECDSA signature algorithm. Files dnet_key.dat and wallet.dat should be kept in secret.
  
![New files in folder](https://i.imgur.com/b6egFQf.png)

During this process, the wallet may not respond during a short time. Depending on the technical specification of your computer, it can take several minutes.  

### 8. Done
Now your wallet is running. You can see your address showed in the corresponding box (Account:). 

![Finished](https://i.imgur.com/Sl4nWvl.png)

<a name="cli"></a>
## CLI

### 1. Go to the download section on the official site [xdag.io](http://xdag.io/index.html#wallet)

![Wallet Downloads](https://i.imgur.com/BEPQcbL.png)

### 2. Download the zip archive of your choice:

**64 bit wallet** for 64 bit Windows Console and GUI executables (x64)

**32 bit wallet** for 32 bit Windows Console and GUI executables (x86)

**Source** if you want to build the software from source using MS Visual Studio.

### 3. Unpack the archive in any folder of your choice on your PC.

### 4. Create a bat file for ease of use

Copy and paste the following in a Notepad document. Feel free to use your favorite pool address instead of the one we provide here.
```bat
xdag -m 0 pool.socialpools.net:13655
```

Save this document as run.bat in the same folder as the wallet files you extracted earlier. When you want to start the wallet, you simply have to double click the bat file.

![Create bat file](https://i.imgur.com/VBjtebt.png)

### 5. Run the CLI by double clicking the bat file

### 6. Create a password
After running the bat file, the wallet will ask you to set up a password, and a confirmation of it. You can let the password be blank at your own risk. Save this password in a secure location. If you lose the password, you will not be able to access your funds.  

Type in your password. Please note that it will not show up for security reasons.
![CLIPassword1](https://i.imgur.com/EzHQ4d9.png)
![CLIPassword2](https://i.imgur.com/VFlK4NT.png)

### 7. Set random key  
After you have setup your password, you will be asked to enter a random character sequence. It is recommended to choose a truly random or pseudo-random sequence.

![CLIRandomKey](https://i.imgur.com/BDWHQSL.png)

The entered characters will be used to generate random keys. After that, the program will create the file dnet_key.dat with a random key for the RSA algorithm of the transport layer within a few minutes. In addition, the file dnet_key.dat will be used to generate random data after each subsequent start of the program. The program will also create the wallet.dat file with private keys for the ECDSA signature algorithm. Files dnet_key.dat and wallet.dat should be kept in secret.
  
![New files in folder](https://i.imgur.com/b6egFQf.png)

During this process, the wallet will show the text *Generating host keys...*. Depending on the technical specification of your computer, it can take several minutes. Do note close the window until this has finished.

![CLIGeneratingHostKey](https://i.imgur.com/7JsUtoN.png)

### 8. Done
Once the generation of host keys has finished, you will see the following output: 

![CLIFinished](https://i.imgur.com/OeU1ZaS.png)

### 9. Help

Use the help command to access the help documentation in the CLI. It is copied here for your convenience:

```xdag> help
Commands:
  account [N] - print first N (20 by default) our addresses with their amounts
  balance [A] - print balance of the address A or total balance for all our addresses
  block [A]   - print extended info for the block corresponding to the address or hash A
  exit        - exit this program (not the daemon)
  help        - print this help
  keygen      - generate new private/public key pair and set it by default
  level [N]   - print level of logging or set it to N (0 - nothing, ..., 9 - all)
  miners      - for pool, print list of recent connected miners
  mining [N]  - print number of mining threads or set it to N
  net command - run transport layer command, try 'net help'
  pool [CFG]  - print or set pool config; CFG is miners:fee:reward:direct:maxip:fund
  run         - run node after loading local blocks if option -r is used
  state       - print the program state
  stats       - print statistics for loaded and all known blocks
  terminate   - terminate both daemon and this program
  xfer S A    - transfer S our XDAG to the address A
xdag>
```