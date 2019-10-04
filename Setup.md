<H2>B. Setup Apache</H2>
<p>
1. Download Apache 2.4 and above from http://www.apachelounge.com/download/<br>
　Extract the zip copy Apache24 to the root of C:\. This will be C:\Apache24 when it is all done. 
</p>
<p>
2. Download and install Microsoft Visual C++ VS 2015 x64 from<br> 
　https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads<br> 
　this is required for Apache to run.
</p>
<p>
3. Download php-7.1.6-Win32-VC14-x64(thread safe) from http://windows.php.net/download/<br>
　Extract and rename folder to php and move to C:\. 
</p>
<p>
4. Edit Apache's config file, c:\Apache24\conf\httpd.conf and add the following lines to the bottom of the file.
<PRE><CODE>LoadModule php7_module "c:/php/php7apache2_4.dll"
AddHandler application/x-httpd-php .php
# configure the path to php.ini
PHPIniDir "C:/php"
LoadFile "C:/php/libpq.dll"</CODE></PRE>
</p>
<p>
5. Find Directory index and add index.php.<br> 
　To let us to add index.php to Apache's list just in case we want to have a starting page as php.<br>
　DirectoryIndex index.html index.php
</p>
<p>
6. Register the path where the application reside.<br>
　This is done by editing the PATH variable.<br>
　Add the following to PATH in Environment variables.
<PRE><CODE>;c:\php;c:\Apache24;c:\Apache24\bin
(Control Panel → System Properties → Advanced → Environment Variables → System variables → Path). </CODE></PRE>
　We can also set this from the command prompt.<br>
set PATH "%PATH%;c:\php;c:\apache24;c:\apache24\bin"/M



7. Save and reboot the system.
 Next we need to input a value for ServerName variable.
 You will have to un-comment it. Save the changes to the config file.
 Next move to the Register Apache Service step. 

8. Register Apache Service
 Open a command prompt and type. 

c:\apache24\bin\httpd -k install



If do not want Apache starting automatically at start-up/reboot:
 Command line 

c:\%gt sc config Apache2.4 start= demand



Now lets check Apache settings by issuing the command 

c:\Apache24\bin\httpd -S



At this point we can start Apache service and open a web browser and go to localhost and get the Apache It Works! page.

9. PHP Edits
 Edits php.ini file to tell it to load support for mysql and the location for the extensions.
 Since there is not a already set php.ini file we need to rename one of the two examples to php.ini.

 Rename c:\php\php.ini-development to php.ini

 Now let's edit php.ini
 Uncomment extension directory. 

; Directory in which the loadable extensions (modules) reside.
; http://php.net/extension-direct
; extension_dir = "./"
; On windows:
extension_dir = "ext"

Uncomment mysql module
extension=php_mysqli.dll



Save the changes and open a command prompt. Check to make sure it shows loaded modules. 

C:\%gt php -m

