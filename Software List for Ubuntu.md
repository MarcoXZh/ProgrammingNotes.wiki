Ubuntu Software Center
======================

1. Bumble Bee (NVIDIA driver solution)
   ```sh
    sudo apt-get install bumblebee bumblebee-nvidia primus linux-headers-generic
    lspci | grep -i vga
   ```

2. 7zip

3. Adobe Flash Player && Pepper Flash Plugin

4. Chinese Calendar

5. Chromium

6. Firefox Addons: ChmFox, Firebug*

7. Dropbox

   If update from source code, you can find current installation at
   ```$HOME/.dropbox-dist``` or    ```/var/lib/dropbox/.dropbox-dist```

8. Java
   ```sh
   sudo add-apt-repository ppa:webupd8team/java
   sudo apt-get update
   sudo apt-get install oracle-java8-installer
   ```

9. Texmaker
   ```sh
   sudo add-apt-repository ppa:tsvetko.tsvetkov/trusty-backports
   sudo apt-get update
   sudo apt-get install texmaker
   ```

10. R-base, R-base-dev*
   ```sh
   sudo add-apt-repository "deb http://cran.rstudio.com/bin/linux/ubuntu $(lsb_release -cs)/"
   sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
   sudo apt-get update
   sudo apt-get install r-base r-base-dev
   ```

11. GIT

12. Eclipse

    + Download Eclipse IDE package

    + Extract it and get the ```eclipse``` folder, move it to ```/usr/lib/```:
      ```sh
      sudo mv eclipse/ /usr/lib/eclipse/
      ```

    + Create a launcher shortcut:
      ```sh
      sudo gedit /usr/share/applications/eclipse.desktop
      ```

    + Paste the following content into the ```eclipse.desktop``` file and save:
      ```sh
      [Desktop Entry]
      Name=Eclipse
      Type=Application
      Exec=/usr/lib/eclipse/eclipse
      Terminal=false
      Icon=/usr/lib/eclipse/icon.xpm
      Comment=Integrated Development Environment
      NoDisplay=false
      Categories=Development;IDE;
      Name[en]=Eclipse
      ```

    + Now the Eclipse IDE can be found from the Unity Dash

13. Python-PIP

14. TexLive

15. RStudio*

16. GIMP

17. Inkscape

18. Banshee

19. VLC

20. GStreamer

