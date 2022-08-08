Building (MacOS)

```shell
brew install openssl@1.1 qt@5 qtkeychain

mkdir build
cd build

cat > configure.sh <<- EOM
#!/bin/sh
export OPENSSL_ROOT_DIR="\$(sh -c "echo /usr/local/Cellar/openssl@1.1/* | tr ' ' '\n' | tail -n1")"
export Qt5_DIR="\$(sh -c "echo /usr/local/Cellar/qt@5/* | tr ' ' '\n' | tail -n1")"

echo "OPENSSL_ROOT_DIR=\$OPENSSL_ROOT_DIR"
echo "Qt5_DIR=\$Qt5_DIR"

cmake .. -DCMAKE_INSTALL_PREFIX=~/nextcloud-desktop-client \
         -DCMAKE_BUILD_TYPE=Debug \
         -DBUILD_TESTING=1 \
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