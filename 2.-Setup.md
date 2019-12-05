<H2>B. Setup potato.js</H2>

1. Download the library files from https://github.com/potatoscript/potato.js<br>

2. Move the downloaded libraries files into js folder and include them inside your html file as image below.<br>
[[https://github.com/potatoscript/homepage/blob/master/docs/setupPotato.png|width=800px|alt=Potato]]

3. Run your application as:  http://localhost/potato/potato.html<br>
But before that you got to setup your localhost or web server by installing Apache or IIS.

<H2>C. Setup Apache</H2>
To use the library for your Web application you need a web server service.<br>
Apache is the most widely used web server software.<br> 
Developed and maintained by Apache Software Foundation,<br> 
Apache is an open source software available for free.<br><br>

You can install the Apache from XAMPP https://www.apachefriends.org/download.html<br>
or from http://www.apachelounge.com/download/ and install it manually as below or<br> 
watch my youtube at https://youtu.be/Eyj2oz_Uqms<br>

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
LoadFile "C:\php\libpq.dll"</CODE></PRE>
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
<PRE><CODE>;c:\php;c:\Apache24;c:\Apache24\bin</CODE></PRE>
Control Panel → System Properties → Advanced → Environment Variables → System variables → Path. </CODE></PRE><br><br>
　We can also set this from the command prompt.<br>
<PRE><CODE>set PATH "%PATH%;c:\php;c:\apache24;c:\apache24\bin"/M</CODE></PRE>
</p>
<p>
7. Save and reboot the system.<br>
　Next we need to input a value for ServerName variable.<br>
　You will have to un-comment it. Save the changes to the config file.<br>
　Next move to the Register Apache Service step. 
</p>
<p>
8. Register Apache Service<br>
　■ Open a command prompt and type. 
<PRE><CODE>c:\apache24\bin\httpd -k install</CODE></PRE>
　■ If do not want Apache starting automatically at start-up/reboot:<br>
　Command line <br>
<PRE><CODE>c:\%gt sc config Apache2.4 start= demand</CODE></PRE>
　■ Now lets check Apache settings by issuing the command<br> 
<PRE><CODE>c:\Apache24\bin\httpd -S</CODE></PRE>
　■ At this point we can start Apache service and open a web browser and go to localhost<br> 
　and get the Apache It Works! page.
</p>
<br><br>
<p>
9. PHP Edits<br>
　Edits php.ini file to tell it to load support for mysql and the location for the extensions.<br>
　Since there is not a already set php.ini file we need to rename one of the two examples to php.ini.<br>

 <PRE><CODE>Rename c:\php\php.ini-development to php.ini</CODE></PRE>

　Now let's edit php.ini<br>

■ Uncomment extension directory and write full path on it. 
<PRE><CODE>; Directory in which the loadable extensions (modules) reside.
; http://php.net/extension-direct
; extension_dir = "./"
; On windows:
extension_dir = "c:\php\ext"</CODE></PRE>
<br>
■ For mysql user:<br> 
　Uncomment mysql module and add full path to it<br>
<PRE><CODE>extension=c:\php\ext\php_mysqli.dll</CODE></PRE>
<br>
■ For pgsql user:<br> 
　Uncomment pgsql module and add full path to it<br>
<PRE><CODE>extension=c:\php\ext\php_pgsql.dll</CODE></PRE>
<br>
■ Save the changes and open a command prompt. Check to make sure it shows loaded modules. 

<PRE><CODE>C:\> php -m</CODE></PRE>
<br>
■ Check to make sure the php.ini was loaded successfully. 

<PRE><CODE>C:\> php --ini</CODE></PRE>
you should see the output as below <br>
<PRE><CODE>Loaded Configuration File:  C:\php\php.ini</CODE></PRE>

</p>
