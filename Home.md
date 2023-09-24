## Building: MacOS

Hint: Build fails if `qt` (v6 or newer) is in the PATH

```shell
brew install cmake extra-cmake-modules
brew install openssl@1.1 qt@5 inkscape

mkdir build
cd build

cat > configure.sh <<- EOM
#!/bin/sh
export OPENSSL_ROOT_DIR="$(brew --prefix openssl@1.1)"
export Qt5_DIR="$(brew --prefix qt@5)"
export PATH="\$PATH:\$Qt5_DIR/bin"
export QT_MAJOR_VERSION=5

echo "OPENSSL_ROOT_DIR=\$OPENSSL_ROOT_DIR"
echo "Qt5_DIR=\$Qt5_DIR"

# qt5keyhcain
KEYCHAIN_SRC="./qtkeychain"
if [[ ! -d \$KEYCHAIN_SRC ]] ; then
    git clone https://github.com/frankosterfeld/qtkeychain.git "\$KEYCHAIN_SRC" || exit 1
fi
if [[ ! -e ~/nextcloud-desktop-client/lib/libqt5keychain.dylib ]] ; then
    ( cd \$KEYCHAIN_SRC \\
      && cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=~/nextcloud-desktop-client \\
      && make \\
      && make install ) || exit 1
fi

# kf5archive
KF5ARCHIVE_SRC="./kf5archive"
if [[ ! -d \$KF5ARCHIVE_SRC ]] ; then
    git clone --branch kf5 https://invent.kde.org/frameworks/karchive.git "\$KF5ARCHIVE_SRC" || exit 1    
fi
if [[ ! -e ~/nextcloud-desktop-client/lib/libkf5archive.dylib ]] ; then
    ( cd \$KF5ARCHIVE_SRC \\
      && git checkout v5.109.0 \\
      && cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=0 -DCMAKE_INSTALL_PREFIX=~/nextcloud-desktop-client \\
      && make \\
      && make install ) || exit 1
fi

cmake .. -DCMAKE_INSTALL_PREFIX=~/nextcloud-desktop-client \\
         -DCMAKE_BUILD_TYPE=Debug \\
         -DBUILD_TESTING=1 \\
         -DECM_ENABLE_SANITIZERS=address

echo "- Make with:"
echo "  make"

echo "- Run with:"
echo "  bin/nextcloud --logfile nextcloud.log --logdebug"

echo "- Test with:"
echo "  ctest --output-on-failure --timeout 120 --stop-on-failure bin/"
EOM

chmod +x configure.sh
./configure.sh
make
```

## Building: Windows

Prerequisites: Visual Studio 2019, `cmake`, `python3` & `git`. Use VC2019 x64 console for building, ensure all tools are in the `PATH`.

```bat
REM Init
mkdir C:\build
cd C:\build
git clone https://github.com/nextcloud/desktop.git nextcloud-desktop
git clone -q --depth=1 https://invent.kde.org/packaging/craftmaster.git

copy nextcloud-desktop\craftmaster.ini craftmaster\
cd C:\build\craftmaster
echo python CraftMaster.py --config craftmaster.ini --target windows-msvc2019_64-cl -c %* > craft.bat

REM Adjust the python path in the config (can both point to python3)
notepad craftmaster.ini

craft --add-blueprint-repository [git]https://github.com/nextcloud/desktop-client-blueprints.git
craft craft
craft --install-deps nextcloud-client

REM Compile
cd C:\build\craftmaster
craft --src-dir C:\build\nextcloud-desktop nextcloud-client

REM Run tests
set PATH=%PATH%;C:\build\windows-msvc2019_64-cl\bin
cd C:\build\windows-msvc2019_64-cl\build\nextcloud-client\work\build
ctest --output-on-failure --timeout 300
```
