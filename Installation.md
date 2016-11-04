## How to install
1. Make sure you have java >= 1.7 running, to check if you have a java running  
    * bring up a command prompt by press <kbd>❖</kbd> + <kbd>R</kbd>, then type `cmd` then <kbd>ENTER</kbd>

        ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/cmd.png)

    * type `java -version` you should see something similar to
        
        ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/java.png)

       If not, you can get the latest java from this link - [64-bits](http://download.oracle.com/otn-pub/java/jdk/8u111-b14/jre-8u111-windows-x64.exe) / [32-bits](http://download.oracle.com/otn-pub/java/jdk/8u111-b14/jre-8u111-windows-i586.exe)

2. Download the zip file and unzip it - [checkbill-v1.0-beta.zip](https://github.com/loma/checkbill/releases/download/v1.0-beta/checkbill-v1.0-beta.zip)
    
    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/extract.png)    

    * right-click on the zip file and choose `Extract All...`

    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/extract.2.png)

    * you should see files like below

    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/extract.3.png)
3. We are using Saysettha OT font. Font file is included in the zip file
    * to install font file, double-click to open the font file `saysettha_ot.ttf` and click `Install`

    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/font.png)

    * _alternatively you can copy the font file to_ `C:/windows/fonts`
4. Double-click on the `checkbill-v1.0-beta.jar` to start the application

## Initial database setup
1. Checkbill comes with default database (derby), it's not recommended to use for production

    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/init-db.png)
   
    ...waiting for a while for the installation to complete
2. You should see the login screen like below, and click on `Administrator` to start

    ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/login.png)

3. And it's done! You can start using Checkbill
 
   ![](https://dl.dropboxusercontent.com/u/14251079/checkbill-installation/sales.png)

   check out the tutorial for the [basic usage](https://github.com/loma/checkbill/wiki/Basic-Usage)