Ubuntu Software Center
======================

1. Bumble Bee (NVIDIA driver solution)
   ```sh
    sudo apt-get install bumblebee bumblebee-nvidia primus linux-headers-generic
    lspci | grep -i vga
   ```

2. 7zip

3. Adobe Flash Player

4. Pepper Flash Plugin

5. Chinese Calendar

6. Chromium

7. Firefox Addons: ChmFox, Firebug*

8. Dropbox

   If update from source code, you can find current installation at
   ```$HOME/.dropbox-dist``` or    ```/var/lib/dropbox/.dropbox-dist```

9. GIMP

10. Inkscape

11. Banshee

12. GStreamer

13. Java
   ```sh
   sudo add-apt-repository ppa:webupd8team/java
   sudo apt-get update
   sudo apt-get install oracle-java8-installer
   ```

13. GIT

14. Python-pip

15. Eclipse

16. TexLive

17. Texmaker
   ```sh
   sudo add-apt-repository ppa:tsvetko.tsvetkov/trusty-backports
   sudo apt-get update
   sudo apt-get install texmaker
   ```

18. R-base, R-base-dev*
   ```sh
   sudo add-apt-repository "deb http://cran.rstudio.com/bin/linux/ubuntu $(lsb_release -cs)/"
   sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
   sudo apt-get update
   sudo apt-get install r-base r-base-dev
   ```

19. RStudio*
