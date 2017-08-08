Below is the script, just paste this into a new file and save it in the directory you will be working in.

    cd ~/
    if [ ! -d "cemu" ]; then
        git clone https://github.com/CE-Programming/CEmu.git cemu
        if [ $? -ne 0 ]; then
            echo "Clone Failed! Check your Network Connection."
            exit
        fi
        cd ~/cemu
    else
        cd ~/cemu
        git pull -q
        if [ $? -ne 0 ]; then
            echo "Pull Failed! Check your Network Connection."
            exit
         fi
    fi
    
    mkdir -p build && cd build && qmake ../gui/qt/CEmu.pro && make && mv CEmu ../
    if [ $? -ne 0 ]; then
        echo "Build failed. Please contact developers."
    else
        echo "Run via ./CEmu in ~/cemu/"
    fi

----

Now that you have the built script saved, `cd` to the directory you saved it in and run it.

Once it is complete, to run CEmu, just `cd ~/cemu` and execute '`./CEmu`.

## Pointing PATH to CEmu
To run CEmu with one command i.e `CEmu` follow these steps.
open your `.bashrc` file and add this line: `export PATH=$PATH:~/cemu`

## Automating the Build Script
To automate the build script, open up your file manager as root, `cd /etc/` and search cron. You will find 4 folders, just copy/paste your build script into one of the folders with the appropriate names. (`cron.hourly` for hourly runs, `cron.daily` for daily runs, and so on)