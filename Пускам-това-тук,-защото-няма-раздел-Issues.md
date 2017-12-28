При опит за компилиране на сорса (с команда make) излизат тези грешки:

```
[ 62%] Building CXX object src/CMakeFiles/ConnectivityTool.dir/ConnectivityTool/ConnectivityTool.cpp.o
[ 62%] Linking CXX executable connectivity_tool
/usr/bin/ld: StreamTools.cpp.o: plugin needed to handle lto object
/tmp/ccnrgGjc.ltrans1.ltrans.o: In function `std::_Function_handler<void (), handle_request_stat(boost::program_options::variables_map&, unsigned long)::{lambda()#4}>::_M_invoke(std::_Any_data const&) [clone .lto_priv.444]':
<artificial>:(.text+0xcd3): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
<artificial>:(.text+0xd06): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
<artificial>:(.text+0xe5b): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
<artificial>:(.text+0xe9e): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
/tmp/ccnrgGjc.ltrans1.ltrans.o: In function `std::_Function_handler<void (), handle_request_stat(boost::program_options::variables_map&, unsigned long)::{lambda()#3}>::_M_invoke(std::_Any_data const&) [clone .lto_priv.446]':
<artificial>:(.text+0x1200): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
/tmp/ccnrgGjc.ltrans1.ltrans.o:<artificial>:(.text+0x122d): more undefined references to `Common::write(Common::IOutputStream&, void const*, unsigned long)' follow
/tmp/ccnrgGjc.ltrans15.ltrans.o: In function `(anonymous namespace)::loadSection(Common::IInputStream&) [clone .lto_priv.382]':
<artificial>:(.text+0x41e): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0x459): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0x4be): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0x51a): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0x545): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0x580): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0x5b9): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
/tmp/ccnrgGjc.ltrans15.ltrans.o: In function `(anonymous namespace)::loadValue(Common::IInputStream&, unsigned char)':
<artificial>:(.text+0x967): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0x9d4): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0xa14): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0xa44): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0xa74): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
<artificial>:(.text+0xaa4): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
/tmp/ccnrgGjc.ltrans15.ltrans.o:<artificial>:(.text+0xac4): more undefined references to `Common::read(Common::IInputStream&, void*, unsigned long)' follow
/tmp/ccnrgGjc.ltrans15.ltrans.o: In function `(anonymous namespace)::loadValue(Common::IInputStream&, unsigned char)':
<artificial>:(.text+0xbac): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0xbe7): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0xc89): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0xd19): undefined reference to `Common::read(Common::IInputStream&, unsigned char&)'
<artificial>:(.text+0xd4c): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
/tmp/ccnrgGjc.ltrans20.ltrans.o: In function `(anonymous namespace)::writeElementName(Common::IOutputStream&, Common::StringView) [clone .constprop.205]':
<artificial>:(.text+0xa7): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
<artificial>:(.text+0xb7): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
/tmp/ccnrgGjc.ltrans20.ltrans.o: In function `Crypto::serialize(Crypto::Signature&, Common::StringView, CryptoNote::ISerializer&) [clone .constprop.191]':
<artificial>:(.text+0x12d9): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
<artificial>:(.text+0x12e9): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
/tmp/ccnrgGjc.ltrans24.ltrans.o: In function `(anonymous namespace)::writeArraySize(Common::IOutputStream&, unsigned long) [clone .lto_priv.217]':
<artificial>:(.text+0xc1): undefined reference to `Common::write(Common::IOutputStream&, void const*, unsigned long)'
/tmp/ccnrgGjc.ltrans24.ltrans.o:<artificial>:(.text+0xf7): more undefined references to `Common::write(Common::IOutputStream&, void const*, unsigned long)' follow
/tmp/ccnrgGjc.ltrans25.ltrans.o: In function `CryptoNote::KVBinaryInputStreamSerializer::KVBinaryInputStreamSerializer(Common::IInputStream&)':
<artificial>:(.text+0xb98): undefined reference to `Common::read(Common::IInputStream&, void*, unsigned long)'
collect2: error: ld returned 1 exit status
src/CMakeFiles/ConnectivityTool.dir/build.make:113: recipe for target 'src/connectivity_tool' failed
make[3]: *** [src/connectivity_tool] Error 1
make[3]: Leaving directory '/home/test2/levcoin-master/build/release'
CMakeFiles/Makefile2:955: recipe for target 'src/CMakeFiles/ConnectivityTool.dir/all' failed
make[2]: *** [src/CMakeFiles/ConnectivityTool.dir/all] Error 2
make[2]: Leaving directory '/home/test2/levcoin-master/build/release'
Makefile:94: recipe for target 'all' failed
make[1]: *** [all] Error 2
make[1]: Leaving directory '/home/test2/levcoin-master/build/release'
Makefile:20: recipe for target 'build-release' failed
make: *** [build-release] Error 2
test2@computer:~/levcoin-master$
```

Иначе в папката build се намират демона (livecoind) и портфейла  (simplewallet).