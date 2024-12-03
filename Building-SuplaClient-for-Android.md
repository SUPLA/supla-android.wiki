Steps to build libsuplaclient.so files for Android development:

Preconditions:
1. Checkout [OpenSSL for Android](https://github.com/SUPLA/OpenSSL-for-Android)
2. Setup variables
    - NDK_ROOT - place where Android NDK R23B is downloaded
    - SUPLA_ANDROID - place where [supla-android](https://github.com/SUPLA/supla-android) is download
    - OPENSSL_ANDROID - pointing to repo from 1. point

Building:
1. Start the `$OPENSSL_ANDROID/build_android.sh` script.
2. Start the `$SUPLA_CORE/supla-client/Android/build_android.sh` script.