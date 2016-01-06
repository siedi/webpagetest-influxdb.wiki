We want to run the test agent on our virtual host running Debian Jessie, without any display of course.

- Install the virtual framebuffer Xvfb and some further modules with `sudo aptitude install xvfb x11-xkb-utils xfonts-100dpi xfonts-75dpi xfonts-scalable xfonts-cyrillic`. There might be some more which I have forgotten or have been on my system already.

- Configure Xvfb to start automatically in the background. As we are using Jessie with systemd we need to 

    - Create the services file `/etc/systemd/system/xvfb.service`
        ```
        [Unit]
        Description=Virtual Frame Buffer X Server
        After=network.target

        [Service]
        ExecStart=/usr/bin/Xvfb :99 -screen 0 1024x768x24 -ac -nolisten tcp

        [Install]
        WantedBy=multi-user.target
        ```

    - Enable with `sudo systemctl enable xvfb.service`

    - Start with `sudo systemctl start xvfb.service`
    
- Install Chrome from Google

    We are using Googles repo, therefore:
    ```
    wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
    sudo echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list
    sudo aptitude install chrome
    ```
    It might complain that there are some packages missing, just install them as well.

- Fix Chrome startup script

    - The WebPagetest agent will start the program `chrome`, but this doesn't exist in the path, So we will create a symlink: `sudo ln -s /opt/google/chrome/google-chrome /usr/bin/chrome`.

    - We have to tell the google-chrome script to use our Xvfb display. Edit the file `/opt/google/chrome/google-chrome` and add the following line after the `#!/bin/bash`: `export DISPLAY=:99`.

    - Disable gpu in chrome, again edit the file `/opt/google/chrome/google-chrome`. Pretty much add the end, change the lines so they are looking like this:
        ```
        if [[ -n "$CHROME_USER_DATA_DIR" ]]; then
          # Note: exec -a below is a bashism.
          exec -a "$0" "$HERE/chrome"  \
            --user-data-dir="$CHROME_USER_DATA_DIR" --disable-gpu "$@"
        else
          exec -a "$0" "$HERE/chrome" --disable-gpu  "$@"
        fi
        ```
- Finally, start the agent.
    Right now, I start it in a screen session. *It has to run as a normal user, Chrome doesn't support root*. Don't forget to change the ownership of the agent's folder the that user first: `chown -R user /var/www/webpagetest/agent/js/`
    Start the agent (replace the location with whatever you have configured in your locations.ini):
    `/var/www/webpagetest/agent/js/wptdriver.sh --serverUrl http://webpagetest.your_domain.com -b chrome -i -l Jiffy`

- To watch the agent during the test, use VNC.
    - Install the VNC server x11vnc `sudo aptitude install x11vnc`
    - Start the VNC server `x11vnc -localhost -display :99`. There is no authentication, but as it listens to localhost only, it should be ok. Also, after you connect once, it will stop the process again.
    - From you local machine, ssh with port forwarding for vnc, something like this `ssh -L 5900:127.0.0.1:5900 <your_agent_host>``
    - Start your VNC viewer on your local machine, connect to 127.0.0.1 and have fun watching your test.

**Not working / tbd:**
- Traffic shaping: ipfw is not available under Debian, you have to select "native connection (no traffic shapping)"
- You will see something like `chrome STDERR: Xlib:  extension "RANDR" missing on display`, this is ok. Tests will work, the library is not implemented in Xvfb yet.
- Video is not supported for local browsers/chrome via xvfb