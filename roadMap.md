# Data's Book on C++
 
## C++
 
### Ön Söz
- Ben kimim?
- Bu Data's Book on C++ nedir?
- Bu dokümantasyon ne öğretecek?
 
---
 
### C++ : Giriş
- **Yazılım Nedir?**
  - **Donanım Nedir?**
  - **Low-Level ve High-Level**
  - **Yazılım Dilleri**
- **C++ Nedir?**
  - **Kısa Tarihçesi**
  - **C ile Farkı**: Neden C++'a geçilir? Ne ekler?
  - **Nasıl Kullanılır?**
  - **Kullanım Alanları**
  - **Prosedürel ve Nesne Yönelimli Programlama**: Nedir? Avantajları
- **C++'ı Kurma**
  - **G++ Kurulumu**: G++ Nedir? GCC ile Farkı? Nasıl Kurulur?
  - **IDE Seçimi**: VS Code
  - **İlk Proje**
- **İlk Kod**: cout ve cin
  - **iostream**: Tanım. `std::cout`, `std::cin`, `std::endl`. Örnek.
  - **C'den Farkı**: printf vs cout. scanf vs cin. Örnek.
  - **Parametreli Programlar Yazma**: argc ve argv. Tanım. Örnek.
- **Derleme Süreci**: Tanım. Neden Önemli?
  - **Ön İşleme (Preprocessor) (.i)**: Makro genişletme. Header birleştirme. Örnek.
  - **Derleme (.o)**: Object dosyası. Semboller. Örnek.
  - **Linking**: Object dosyalarını birleştirme. Static vs Dynamic. Link Hataları. Örnek.
  - **C++11 / C++14 / C++17 / C++20**: Standartlar. `-std=c++17` bayrağı. Örnek.
 
---
 
### C++ : Değişkenler
- **Değişkenler Nedir?**: Tanımı. Kullanım Senaryoları
- **Sayısal Değişkenler**
  - **short**: Tanım. unsigned short. Örnek.
  - **int**: Tanım. unsigned int. Örnek.
  - **long**: Tanım. long long. unsigned long. Örnek.
  - **float**: Tanım. Örnek.
  - **double**: Tanım. long double. Örnek.
- **İsimlendirme Kuralları**: Tablo Halinde
- **Char**: Tanım. Örnek.
- **bool**: Tanım. true/false. C ile Farkı. Örnek.
- **auto**: Tanım. Tip Çıkarımı. Örnek.
- **Depolama Sınıfları**: Tanım
  > Tablo Halinde
  - **static**
  - **extern**
  - **register**
- **Kullanıcıdan Değişken Alma**: `std::cin`. Örnek.
- **Değişkenlerin Türünü Değiştirme**: Tanım.
  - **int → float**: Örnek.
  - **float → int**: Örnek.
- **Sabitlik**: `const`. `constexpr`. `#define`. Farkları. Örnek.
- **typedef ve using**: Tanım. Farkları. Örnek.
 
---
 
### C++ : Operatörler
- **Operatörler Nedir?**: Tanımı. Kullanım Senaryoları
- **Atama Operatörü**: Tanım. Örnek.
- **Aritmetik Operatörler**
  - **+**: Tanım. Örnek.
  - **-**: Tanım. Örnek.
  - **\***: Tanım. Örnek.
  - **/**: Tanım. Örnek.
  - **%**: Tanım. Örnek.
  - **Bileşik Atama Operatörleri**: +=, -=, \*=, /=. Örnek.
- **Yorum Satırı**: // ve /* */. Tanım. Örnek.
- **Karşılaştırma Operatörleri**
  - **<, >, <=, >=, ==, !=**: Tanım. Örnek.
- **Mantıksal Operatörler**
  - **!**: Tanım. Örnek.
  - **&&**: Tanım. Örnek.
  - **||**: Tanım. Örnek.
- **Bitwise Operatörler**: &, |, ^, ~, <<, >>. Tanım. Örnek.
- **Ternary**: Tanım. Örnek. Avantajı.
- **sizeof Operatörü**: Tanım. Örnek.

---
 
### C++ : Karar Yapıları
- **Karar Yapısı Nedir?**: Tanım. Program Akışı. Örnek.
- **If-Else if-Else**: Tanım. Örnek.
- **Switch-Case-Default**: Tanım. Örnek.
 
---
 
### C++ : Döngü Yapıları
- **Döngü Nedir?**: Tanım. Örnek.
- **while**: Tanım. Örnek.
- **for**: Tanım. Örnek.
- **Range-Based for**: Tanım. C++11. Örnek.
- **break ve continue**: Tanım. Örnek.
 
---
 
### C++ : Diziler ve Stringler
- **Dizi Nedir?**: Tanım. Örnek. Avantajı.
- **Tek Boyutlu Diziler**: Tanım. Örnek.
  > Temel İşlemler
- **Çok Boyutlu Diziler**: Tanım. Örnek.
  > Temel İşlemler
- **std::array**: Tanım. C dizisi ile Farkı. Örnek.
- **String Yapısı**: Tanım. C-string vs `std::string`. Örnek.
- **std::string Fonksiyonları**: `length`, `substr`, `find`, `replace`, `append`, `compare`. Örnek.
- **std::string_view**: Tanım. Kullanım Senaryosu. Örnek. (C++17)
 
---
 
### C++ : Pointerlar ve Referanslar
- **Pointer Nedir?**: Tanım. Bellek Adresi. Örnek.
- **Pointer Tanımlama**: \* ve & operatörleri. Örnek.
- **Pointer Aritmetiği**: Tanım. Örnek.
- **Pointer ve Fonksiyonlar**: Call by Reference. Referans ile Karşılaştırma. Örnek.
- **Çift Pointer (Double Pointer)**: Tanım. Örnek.
- **NULL ve nullptr**: Tanım. C ile Farkı. Neden `nullptr`? Örnek.
- **Akıllı Pointerlar (Smart Pointers)**: Tanım. Neden Kullanılır?
 
---
 
### C++ : Hata Yönetimi
- **Hata Yönetimi Nedir?**
- **errno**: Tanım. Örnek.
- **perror ve strerror**: Tanım. Örnek.
- **assert**: Tanım. Örnek.
- **İstisna Yönetimi (Exception Handling)**: Tanım. C ile Farkı.
  - **try / catch / throw**: Sözdizimi. Örnek.
 
---
 
### C++ : Fonksiyonlar
- **Fonksiyon Nedir?**: Tanım. main Fonksiyonu.
- **void'li Fonksiyonlar**: Tanım. Örnek.
- **Return'lü Fonksiyonlar**: Tanım. Örnek.
  - **Return Kodları ile Hata Yönetimi**: Tanım. Örnek.
- **Parametreli Fonksiyonlar**: Tanım. Örnek.
  - **Varsayılan Parametreler (Default Parameters)**: Tanım. Örnek.
- **Fonksiyon Aşırı Yükleme (Function Overloading)**: Tanım. Örnek.
- **Özyinelemeli Fonksiyonlar (Recursion)**: Tanım. Örnek.
- **Inline Fonksiyonlar**: Tanım. Makro ile Farkı. Örnek.
- **Lambda Fonksiyonlar**: Tanım. Örnek. (C++11)
- **Fonksiyon Şablonları (Function Templates)**: Tanım. Örnek.
- **Fonksiyon Prototipleri**: Tanım. Neden Gerekli? Örnek.
- **Function Pointers**: Tanım. Kullanım Senaryoları.
  - **Tanımlama ve Kullanma**: Sözdizimi. Örnek.
  - **std::function**: Tanım. Function Pointer ile Farkı. Örnek.
  - **Callback Yapısı**: Tanım. Örnek.
  - **Function Pointer Dizisi**: Tanım. Örnek.
 
---
 
### C++ : Nesne Yönelimli Programlama (OOP)
- **OOP Nedir?**: Tanım. Neden Kullanılır? C ile Karşılaştırma.
- **Sınıf (Class) ve Nesne (Object)**:
  - **Class Tanımlama**: Tanım. Sözdizimi. Örnek.
  - **Erişim Belirleyiciler**: `public`, `private`, `protected`. Tanım. Örnek.
  - **Üye Değişkenler ve Fonksiyonlar**: Tanım. Örnek.
- **Constructor ve Destructor**:
  - **Constructor**: Tanım. Türleri. Örnek.
  - **Destructor**: Tanım. Bellek Yönetimi. Örnek.
  - **Copy Constructor**: Tanım. Deep Copy vs Shallow Copy. Örnek.
  - **Move Constructor**: Tanım. C++11. Örnek.
- **this Pointer**: Tanım. Kullanım. Örnek.
- **Class'lar ile Akıllı Pointer Kullanımı**
  - **unique_ptr**: Tanım. Kullanım. Örnek.
  - **shared_ptr**: Tanım. Referans Sayımı. Örnek.
  - **weak_ptr**: Tanım. Döngüsel Referans Sorunu. Örnek.
- **Class'larla Hata Yönetimi**
  - **Özel Exception Sınıfı Yazma**: Tanım. Örnek.
  - **noexcept**: Tanım. Kullanım. Örnek.
- **Kapsülleme (Encapsulation)**: Tanım. Getter/Setter. Örnek.
- **Kalıtım (Inheritance)**:
  - **Tek Kalıtım**: Tanım. Sözdizimi. Örnek.
  - **Çok Kalıtım**: Tanım. Diamond Problem. Örnek.
  - **protected Kalıtım**: Tanım. Örnek.
- **Çok Biçimlilik (Polymorphism)**:
  - **Fonksiyon Overriding**: Tanım. Örnek.
  - **virtual Fonksiyonlar**: Tanım. vtable. Örnek.
  - **Saf Sanal Fonksiyon (Pure Virtual)**: `= 0`. Soyut Sınıf. Örnek.
  - **override ve final**: Tanım. C++11. Örnek.
- **Soyutlama (Abstraction)**: Tanım. Interface Benzeri Yapı. Örnek.
- **Arkadaş Fonksiyon (Friend Function)**: Tanım. Kullanım Senaryosu. Örnek.
- **static Üyeler**: Tanım. Sınıf Değişkeni. Örnek.
 
---
 
### C++ : Yapılar (Structs) ve Enum
- **Struct Nedir?**: Tanım. C ile Farkı. Class ile Farkı.
- **Struct Tanımlama ve Kullanma**: Tanım. Örnek.
- **Pointer ile Struct Kullanımı**: Tanım. -> operatörü. Örnek.
- **İç İçe Struct**: Tanım. Örnek.
- **Union**: Tanım. Struct ile Farkı. Örnek.
- **enum**: Tanım. Örnek.
- **enum class**: Tanım. enum ile Farkı. Tür Güvenliği. Örnek.
 
---
 
### C++ : Şablonlar (Templates)
- **Template Nedir?**: Tanım. Neden Kullanılır? Kullanım Senaryoları.
- **Fonksiyon Şablonları**: Tanım. Örnek.
- **Sınıf Şablonları**: Tanım. Örnek.
- **Template Özelleştirme (Specialization)**: Tanım. Örnek.
- **Variadic Templates**: Tanım. C++11. Örnek.
 
---
 
### C++ : STL (Standard Template Library)
- **STL Nedir?**: Tanım. Bileşenler. Kullanım Senaryoları.
- **Konteynerler (Containers)**:
  - **std::vector**: Tanım. Dinamik Dizi. Örnek.
    > Metodları
  - **std::list**: Tanım. Doubly Linked List. Örnek.
    > Metodları
  - **std::deque**: Tanım. Örnek.
  - **std::stack**: Tanım. LIFO. Örnek.
    > Metodları
  - **std::queue**: Tanım. FIFO. Örnek.
    > Metodları
  - **std::priority_queue**: Tanım. Heap. Örnek.
  - **std::set / std::multiset**: Tanım. Sıralı Küme. Örnek.
    > Metodları
  - **std::map / std::multimap**: Tanım. Anahtar-Değer. Örnek.
    > Metodları
  - **std::unordered_map**: Tanım. Hash Tablosu. map ile Farkı. Örnek.
  - **std::unordered_set**: Tanım. Örnek.
- **İteratörler (Iterators)**: Tanım. Türleri. Örnek.
- **Algoritmalar (Algorithms)**:
  - **std::sort**: Tanım. Örnek.
  - **std::find**: Tanım. Örnek.
  - **std::for_each**: Tanım. Örnek.
  - **std::transform**: Tanım. Örnek.
  - **std::count / std::count_if**: Tanım. Örnek.
  - **std::accumulate**: Tanım. Örnek.
- **std::pair ve std::tuple**: Tanım. Örnek.
- **std::optional**: Tanım. C++17. Örnek.
- **std::variant**: Tanım. C++17. Örnek.
 
---
 
### C++ : Bellek Yönetimi
- **Bellek Yönetimi Nedir?**: Stack vs Heap. Tanım. C ile Farkı.
- **Memory Layout**: Programın RAM'deki Yapısı. Görselleştirme.
  - **Text Segment**: Kod. Salt Okunur. Tanım.
  - **Data Segment**: Global ve Static Değişkenler. Initialized vs Uninitialized (BSS). Tanım.
  - **Stack**: Otomatik Ömürlü Değişkenler. LIFO. Stack Frame. Tanım.
  - **Heap**: Dinamik Bellek. new/delete. Tanım.
  - **Segment Hataları**: Segmentation Fault. Neden Olur? Örnek.
- **new ve delete**: Tanım. malloc/free ile Farkı. Örnek.
- **new[] ve delete[]**: Dizi Belleği. Örnek.
- **Akıllı Pointer ile Bellek Yönetimi**: RAII Prensibi. Tanım. Örnek.
- **Placement new**: Tanım. İleri Seviye Kullanım. Örnek.
- **Bellek Hataları**: Dangling Pointer. Buffer Overflow. Memory Leak. Örnek.
- **RAM'de İletişim (Shared Memory)**: Tanım. Kullanım Senaryoları.
  - **mmap**: Tanım. Örnek.
  - **POSIX Shared Memory**: shm_open. shm_unlink. Örnek.
  - **Windows Shared Memory**:
    - **File Mapping Nedir?**: CreateFileMapping. Tanım. Parametreler.
    - **Belleğe Bağlama**: MapViewOfFile. Tanım. Örnek.
    - **Bağlantıyı Kesme**: UnmapViewOfFile. CloseHandle. Örnek.
 
---
 
### C++ : Dinamik Liste Yapımı
- **Dinamik Liste Nedir?**: Tanım. Array ile Farkı. Kullanım Senaryoları.
- **Linked List**: Tanım. Node Yapısı. Örnek.
  - **Tek Yönlü (Singly)**: Tanım. Örnek.
  - **Çift Yönlü (Doubly)**: Tanım. Örnek.
  - **Dairesel (Circular)**: Tanım. Örnek.
- **Stack (Yığın)**: Tanım. LIFO. Örnek.
  > Metodları
- **Queue (Kuyruk)**: Tanım. FIFO. Örnek.
  > Metodları
- **Generic Liste**: Template ile genel liste. Örnek.
- **STL ile Liste Yapıları**: std::list, std::stack, std::queue. Karşılaştırma.
 
---
 
### C++ : Dosya İşlemleri
- **Dosya İşlemleri Nedir?**
- **fstream Kütüphanesi**: Tanım. `ifstream`, `ofstream`, `fstream`. C ile Farkı.
- **Dosya Açma ve Kapama**: `open()`. `close()`. Modlar. Örnek.
  > Metodları
- **Dosya Yazma İşlemleri**: `<<` operatörü. `write()`. Örnek.
  > Metodları
- **Dosya Okuma İşlemleri**: `>>` operatörü. `getline()`. `read()`. Örnek.
  > Metodları
- **Dosya Konumlandırma**: `seekg`. `seekp`. `tellg`. `tellp`. Örnek.
- **İkili (Binary) Dosyalar**: Tanım. Örnek.
- **std::filesystem**: Tanım. C++17. Kullanım Senaryoları.
  - **Dosya Varlık Kontrolü**: `exists()`. Örnek.
  - **Dosya Kopyalama/Taşıma**: `copy()`. `rename()`. Örnek.
  - **Klasör Oluşturma/Silme**: `create_directory()`. `remove_all()`. Örnek.
  - **Klasör İçeriğini Listeleme**: `directory_iterator`. Örnek.
  - **Dosya Boyutu ve Bilgisi**: `file_size()`. `last_write_time()`. Örnek.
- **Native Dosya İşlemleri**: Tanım. fstream vs OS API. Kullanım Senaryoları.
  - **Linux — .so Dosyaları**:
    - **Shared Object Nedir?**: .so ve .a Farkı. Dinamik vs Statik.
    - **Derleme**: g++ -shared -fPIC. Örnek.
    - **Yükleme (Runtime)**: dlopen. Tanım. Parametreler. Örnek.
    - **Sembol Çözümleme**: dlsym. Tanım. Örnek.
    - **Hata Yönetimi**: dlerror. Örnek.
    - **Kapatma**: dlclose. Bellek Yönetimi. Örnek.
    - **LD_LIBRARY_PATH**: Tanım. Kullanım. Örnek.
    - **ldd Komutu**: Bağımlılık Analizi. Örnek.
  - **Windows — .dll Dosyaları**:
    - **DLL Nedir?**: .dll ve .lib Farkı. Implicit vs Explicit Linking.
    - **DLL Oluşturma**: `__declspec(dllexport)`. Örnek.
    - **Implicit Linking**: .lib ile Derleme. Tanım. Örnek.
    - **Explicit Linking (Runtime)**: LoadLibrary. Tanım. Parametreler. Örnek.
    - **Sembol Çözümleme**: GetProcAddress. Tanım. Örnek.
    - **Hata Yönetimi**: GetLastError. FreeLibrary. Örnek.
    - **DllMain**: Tanım. DLL_PROCESS_ATTACH / DETACH. Örnek.
    - **Dependency Walker / dumpbin**: Bağımlılık Analizi. Örnek.
- **JSON Dosyası**: JSON Nedir?
  - **JSON Mantığı**: Tanım. Yapısı.
  - **nlohmann/json Kütüphanesi**: Kurulum. Örnek.
  - **JSON Oluşturma**: Örnek.
  - **JSON Yazma**: Örnek.
  - **JSON Okuma**: Örnek.
- **XML Dosyası**: XML Nedir?
  - **XML Mantığı**: Tanım. Yapısı. JSON ile Farkı.
  - **pugixml Kütüphanesi**: Kurulum. Örnek.
  - **XML Okuma**: `load_file()`. `child()`. Örnek.
  - **Node Gezinme**: Örnek.
  - **Attribute Okuma**: `attribute()`. Örnek.
  - **XPath ile Sorgulama**: Tanım. `select_nodes()`. Örnek.
  - **XML Yazma**: `append_child()`. `save_file()`. Örnek.
- **Zstandard ile Sıkıştırılmış Dosyalar**: Tanım. Kullanım Senaryoları.
  - **Zstandard Nedir?**: Kurulum. Örnek.
  - **Kompresyon**: `ZSTD_compress`. Örnek. Sıkıştırma seviyeleri
  - **Dekompresyon**: `ZSTD_decompress`. Örnek.
  - **.zst Formatı**: Tanım. Örnek.
 
---
 
### C++ : Önişlemci (Preprocessor)
- **Önişlemci Nedir?**: Tanım. Derleme Süreci.
- **#include**: Tanım. <> ve "" Farkı. Örnek.
- **#define**: Tanım. Makro. Örnek.
- **#ifdef / #ifndef / #endif**: Koşullu Derleme. Örnek.
- **Header Dosyaları (.h / .hpp)**: Tanım. Oluşturma. Kullanım. Örnek.
- **Makro Fonksiyonlar**: Tanım. Inline ile Farkı. Örnek.
- **Önceden Tanımlı Makrolar**: `__FILE__`, `__LINE__`, `__DATE__`, `__TIME__`, `__cplusplus`. Örnek.
 
---
 
### C++ : CMake ile Kapsamlı Proje
- **CMake Nedir?**: Tanım. Makefile ile Farkı. Kullanım Senaryoları.
- **CMake Kurulumu**: Tanım. Örnek.
- **CMakeLists.txt**: Tanım. Temel Yapı. C++ Standartı Belirleme. Örnek.
- **Çoklu Dosya Projesi**: Tanım. Örnek.
- **Kütüphane Oluşturma**: Static vs Shared. Örnek.
- **Dış Kütüphane Bağlama**: `find_package`. Örnek.
 
---
 
### C++ : Asenkron Programlama
- **Asenkron Nedir?**: Tanım. Senkron vs Asenkron. Kullanım Senaryoları.
- **Thread Nedir?**: Tanım. Process vs Thread. Örnek.
- **std::thread**:
  - **Thread Oluşturma**: `std::thread`. Örnek.
  - **Thread Bekleme**: `join()`. `detach()`. Örnek.
  - **Mutex**: Tanım. Race Condition. `std::mutex`. `std::lock_guard`. Örnek.
  - **Condition Variable**: `std::condition_variable`. Tanım. Örnek.
  - **std::atomic**: Tanım. Lock-Free Programlama. Örnek.
- **std::async ve std::future**: Tanım. Asenkron Görev. Örnek. (C++11)
 
---
 
### C++ : Güvenlik ve Şifreleme
- **Güvenlik Nedir?**: Tanım. Yaygın Açıklar.
- **Buffer Overflow Koruması**: Tanım. Örnek.
- **Input Validation**: Tanım. Örnek.
- **OpenSSL Kütüphanesi**: Kurulum. Tanım.
  - **Hashing**: MD5, SHA-256. Örnek.
  - **Simetrik Şifreleme**: AES. Örnek.
  - **Asimetrik Şifreleme**: RSA. Örnek.
- **Rastgele Sayı Üretme**: `std::random` ile `mt19937`. `<random>`. Örnek.
- **Bellek Temizleme**: `memset`. Örnek.
 
---
 
### C++ : Log Sistemi
- **Loglama Nedir?**: Tanım. Kullanım Senaryoları.
- **Log Seviyeleri**: DEBUG, INFO, TRACE, WARNING, ERROR, FATAL. Tanım.
- **Log Formatı**: Timestamp. Seviye. Mesaj. Örnek.
- **Konsola Loglama**: Tanım. Örnek.
- **Dosyaya Loglama**: Tanım. Örnek.
- **Basit Log Kütüphanesi Yazma**: Tanım. Örnek.
 
---
 
### C++ : Veritabanı İşlemleri (SQLite)
- **Veritabanı Nedir?**: Tanım. Kullanım Senaryoları.
- **SQLite Nedir?**: Tanım. Kurulum.
- **sqlite3 Kütüphanesi**: Tanım. Kurulum. Örnek.
- **Bağlantı Kurma**: `sqlite3_open`. Database Dosyası. Örnek.
- **Veri Ekleme (INSERT)**: Tanım. Örnek.
  > Metodları
- **Veri Sorgulama (SELECT)**: Tanım. Örnek.
  > Metodları
- **Veri Güncelleme (UPDATE)**: Tanım. Örnek.
  > Metodları
- **Veri Silme (DELETE)**: Tanım. Örnek.
  > Metodları
- **Prepared Statements**: Tanım. SQL Injection Koruması. Örnek.
 
---
 
### C++ : HTTP İstekleri Yönetimi
- **HTTP Nedir?**: Tanım. Kullanım Senaryoları.
- **libcurl Kütüphanesi**: Tanım. Kurulum. Örnek.
  - **GET İsteği**: Tanım. Örnek.
  > Seçenekler
  - **Çıktıyı Bir Fonksiyona Gönderme**: Callback
- **Çıktıyı Direkt Bir Dosyaya Gönderme**
- **POST İsteği**: Tanım. Örnek.
  > Seçenekler
 
---
 
### C++ : Socket Programlama
- **Socket Nedir?**: Tanım. Kullanım Senaryoları.
- **TCP vs UDP**: Farkları. Tablo Halinde.
- **TCP Socket**:
  - **Server Oluşturma**: socket, bind, listen, accept. Örnek.
  - **Client Oluşturma**: socket, connect. Örnek.
  - **Veri Gönderme/Alma**: send, recv. Örnek.
- **UDP Socket**:
  - **Server ve Client**: sendto, recvfrom. Örnek.
- **Çok İstemcili Server**: thread ile. Örnek.
 
---
 
### C++ : Test Sistemi
- **Test Nedir?**: Tanım. Önemi. Kullanım Senaryoları.
- **Unit Test Nedir?**: Tanım. Örnek.
- **Google Test (gtest)**: Kurulum. Tanım. Örnek.
- **Catch2**: Kurulum. gtest ile Karşılaştırma. Örnek.
- **Test Yazma Prensipleri**: AAA (Arrange-Act-Assert). Örnek.
- **Mock Nesneler**: Tanım. Google Mock. Örnek.

---

## Qt

### Qt : Giriş
- **Qt Nedir?**: Tanım. Kullanım Alanları. Neden Qt?
  - **Qt Widget vs Qt Quick**: Farkları. Hangisi Ne Zaman Kullanılır?
  - **Qt'nin Tarihçesi**: Kısa Özet.
  - **Lisanslama**: Açık Kaynak vs Ticari.
- **Qt Kurulumu**:
  - **Qt Online Installer**: Tanım. Kurulum Adımları.
  - **Qt Creator IDE**: Tanım. Arayüz Tanıtımı.
  - **Qt Versiyonları**: Qt5 vs Qt6. Farklar.
  - **CMake ile Qt Projesi**: `find_package(Qt6)`. `target_link_libraries`. Örnek.
- **İlk Qt Widget Projesi**:
  - **Proje Yapısı**: `.pro` dosyası. CMakeLists.txt. Örnek.
  - **QApplication**: Tanım. `exec()`. Örnek.
  - **İlk Pencere**: `QWidget`. `show()`. Örnek.
- **Meta-Object System**: Tanım. `QObject`. `Q_OBJECT` makrosu. Neden Gerekli?
- **moc (Meta-Object Compiler)**: Tanım. Derleme Sürecindeki Yeri. Örnek.

---

### Qt : Sinyal ve Slot Mekanizması
- **Sinyal ve Slot Nedir?**: Tanım. Observer Pattern ile Karşılaştırma. Kullanım Senaryoları.
- **Signal Tanımlama**: `signals:`. Sözdizimi. Örnek.
- **Slot Tanımlama**: `slots:`. `public slots`. `private slots`. Örnek.
- **connect() Fonksiyonu**: Tanım. Parametreler. Örnek.
  - **Eski Sözdizimi**: `SIGNAL()` ve `SLOT()` makroları. Örnek.
  - **Yeni Sözdizimi**: Fonksiyon Pointer ile. C++11. Örnek.
  - **Lambda ile connect()**: Tanım. Örnek.
- **disconnect()**: Tanım. Kullanım Senaryoları. Örnek.
- **Sinyal-Slot Bağlantı Türleri**: `Qt::AutoConnection`, `Qt::DirectConnection`, `Qt::QueuedConnection`. Tanım. Tablo Halinde.

---

### Qt : Temel Widget'lar
- **Widget Nedir?**: Tanım. QWidget Hiyerarşisi. Örnek.
- **QLabel**: Tanım. Metin ve Görsel Gösterme. Örnek.
  > Metodları
- **QPushButton**: Tanım. `clicked` sinyali. Örnek.
  > Metodları
- **QLineEdit**: Tanım. Tek Satır Metin Girişi. Örnek.
  > Metodları
- **QTextEdit**: Tanım. Çok Satırlı Metin. Örnek.
  > Metodları
- **QCheckBox**: Tanım. `stateChanged` sinyali. Örnek.
  > Metodları
- **QRadioButton**: Tanım. `QButtonGroup` ile Gruplama. Örnek.
  > Metodları
- **QComboBox**: Tanım. Açılır Liste. Örnek.
  > Metodları
- **QSlider**: Tanım. `valueChanged` sinyali. Örnek.
  > Metodları
- **QSpinBox ve QDoubleSpinBox**: Tanım. Örnek.
  > Metodları
- **QProgressBar**: Tanım. Örnek.
  > Metodları
- **QListWidget**: Tanım. Örnek.
  > Metodları
- **QTableWidget**: Tanım. Örnek.
  > Metodları
- **QTreeWidget**: Tanım. Örnek.
  > Metodları

---

### Qt : Layout Yönetimi
- **Layout Nedir?**: Tanım. Neden Kullanılır? Manuel Konumlandırma ile Farkı.
- **QHBoxLayout**: Tanım. Yatay Dizilim. Örnek.
  > Metodları
- **QVBoxLayout**: Tanım. Dikey Dizilim. Örnek.
  > Metodları
- **QGridLayout**: Tanım. Izgara Düzeni. `rowSpan`. `columnSpan`. Örnek.
  > Metodları
- **QFormLayout**: Tanım. Form Düzeni. Etiket-Alan Çifti. Örnek.
  > Metodları
- **QStackedLayout**: Tanım. Katmanlı Düzen. Örnek.
- **Spacer (Boşluk)**: `QSpacerItem`. `addStretch()`. Örnek.
- **setSizePolicy**: Tanım. `QSizePolicy`. Expanding. Preferred. Örnek.
- **İç İçe Layout Kullanımı**: Tanım. Örnek.

---

### Qt : Ana Pencere (QMainWindow)
- **QMainWindow Nedir?**: Tanım. Bileşenler. Örnek.
- **QMenuBar**: Tanım. Menü Oluşturma. `QMenu`. `QAction`. Örnek.
  > Metodları
- **QToolBar**: Tanım. Araç Çubuğu. İkon Ekleme. Örnek.
  > Metodları
- **QStatusBar**: Tanım. Durum Mesajı. Örnek.
  > Metodları
- **QDockWidget**: Tanım. Kayan Panel. Örnek.
  > Metodları
- **Central Widget**: Tanım. `setCentralWidget()`. Örnek.
- **QAction**: Tanım. Shortcut. `triggered` sinyali. Örnek.
- **Pencere Özellikleri**: `setWindowTitle`. `setWindowIcon`. `resize`. `setMinimumSize`. Örnek.

---

### Qt : Diyaloglar
- **QDialog Nedir?**: Tanım. Modal vs Modeless. Örnek.
- **QMessageBox**: Tanım. Bilgi. Uyarı. Hata. Soru. Örnek.
  > Metodları
- **QFileDialog**: Tanım. Dosya Açma. Kaydetme. Klasör Seçme. Örnek.
  > Metodları
- **QColorDialog**: Tanım. Renk Seçici. Örnek.
- **QFontDialog**: Tanım. Yazı Tipi Seçici. Örnek.
- **QInputDialog**: Tanım. Kullanıcıdan Değer Alma. Örnek.
- **Özel Diyalog Oluşturma**: `QDialog` Türetme. `accept()`. `reject()`. Örnek.

---

### Qt : Stil ve Tema
- **QSS (Qt Style Sheets)**: Tanım. CSS ile Benzerlik. Kullanım. Örnek.
  - **Widget Seçiciler**: Tanım. Örnek.
  - **Özellik Değiştirme**: `color`, `background-color`, `border`, `font`. Örnek.
  - **Pseudo-State**: `:hover`, `:pressed`, `:disabled`, `:checked`. Örnek.
  - **Harici QSS Dosyası Yükleme**: Tanım. Örnek.
- **QFont**: Tanım. Yazı Tipi Ayarları. Örnek.
- **Dark/Light Tema Yapımı**: Tanım. QSS ile Uygulama. Örnek.

---

### Qt : Model/View Mimarisi
- **Model/View Nedir?**: Tanım. MVC ile Karşılaştırma. Neden Kullanılır?
- **QStandardItemModel**: Tanım. Kullanımı. Örnek.
  > Metodları
- **QListView**: Tanım. Model Bağlama. Örnek.
- **QTableView**: Tanım. Model Bağlama. Örnek.
- **QTreeView**: Tanım. Model Bağlama. Örnek.

---

### Qt : Grafikler ve QPainter
- **QPainter Nedir?**: Tanım. Kullanım Senaryoları. Örnek.
- **paintEvent()**: Tanım. Override. Örnek.
- **Temel Çizim İşlemleri**:
  - **Çizgi**: `drawLine()`. Örnek.
  - **Dikdörtgen**: `drawRect()`. `drawRoundedRect()`. Örnek.
  - **Daire/Elips**: `drawEllipse()`. Örnek.
  - **Metin**: `drawText()`. Örnek.
  - **Görsel**: `drawImage()`. `drawPixmap()`. Örnek.
  - **Polygon**: `drawPolygon()`. Örnek.
- **QPen**: Tanım. Renk. Kalınlık. Stil. Örnek.
- **QBrush**: Tanım. Dolgu. Pattern. Örnek.
- **QColor**: Tanım. RGB. HSV. Alpha. Örnek.
- **QPixmap ve QImage**: Tanım. Farkları. Kullanım Senaryoları. Örnek.
- **QIcon**: Tanım. Kullanım. Örnek.

---

### Qt : Veri Yönetimi
- **QString**: Tanım. std::string ile Farkı. Örnek.
  > Metodları
- **QVariant**: Tanım. Dinamik Tip. Kullanım Senaryoları. Örnek.
- **QList ve QVector**: Tanım. std::vector ile Karşılaştırma. Örnek.
  > Metodları
- **QMap ve QHash**: Tanım. std::map ile Karşılaştırma. Örnek.
  > Metodları
- **QSet**: Tanım. Örnek.
- **QByteArray**: Tanım. Binary Veri. Örnek.
- **QJsonDocument**: Tanım. JSON Okuma/Yazma. Örnek.
  > Metodları
- **QSettings**: Tanım. Uygulama Ayarlarını Saklama. Örnek.
  > Metodları
  
---

### Qt : Dosya ve I/O İşlemleri
- **QFile**: Tanım. Dosya Açma/Kapama. Modlar. Örnek.
  > Metodları
- **QTextStream**: Tanım. Metin Okuma/Yazma. Örnek.
  > Metodları
- **QDataStream**: Tanım. Binary Okuma/Yazma. Örnek.
  > Metodları
- **QDir**: Tanım. Klasör İşlemleri. Örnek.
  > Metodları
- **QFileInfo**: Tanım. Dosya Bilgisi. Örnek.
  > Metodları
- **Kaynak Sistemi (Qt Resource System)**: `qrc` Dosyası. `:/` Prefix. CMake Entegrasyonu. Örnek.

---

### Qt : Ağ (Network) İşlemleri
- **Qt Network Modülü**: Tanım. Kurulum. `find_package(Qt6 COMPONENTS Network)`.
- **QNetworkAccessManager**: Tanım. HTTP İstekleri. Örnek.
- **GET İsteği**: `get()`. `QNetworkReply`. Örnek.
- **POST İsteği**: `post()`. Örnek.
- **SSL/HTTPS**: Tanım. `QSslConfiguration`. Örnek.
- **QTcpServer ve QTcpSocket**: Tanım. TCP Sunucu/İstemci. Örnek.
- **QUdpSocket**: Tanım. UDP İletişim. Örnek.
- **QWebSocket**: Tanım. WebSocket İletişimi. Örnek.

---

### Qt : Multithreading
- **Qt'de Thread Yönetimi**: Tanım. `std::thread` ile Farkı.
- **QThread**: Tanım. `run()`. Örnek.
  - **Worker-Thread Paterni**: Tanım. Sinyal-Slot ile İletişim. Örnek.
  - **moveToThread()**: Tanım. Kullanım. Örnek.
- **QMutex**: Tanım. `lock()`. `unlock()`. Örnek.
- **QtConcurrent**: Tanım. `run()`. `map()`. `filter()`. Örnek.

---

### Qt : Veritabanı İşlemleri (Qt SQL)
- **Qt SQL Modülü**: Tanım. Kurulum. `find_package(Qt6 COMPONENTS Sql)`.
- **Desteklenen Veritabanları**: SQLite. PostgreSQL. MySQL. ODBC. Tablo Halinde.
- **QSqlDatabase**: Tanım. Bağlantı Kurma. Örnek.
- **QSqlQuery**: Tanım. SQL Çalıştırma. Örnek.
  > Metodları
- **Veri Ekleme (INSERT)**: Tanım. Örnek.
- **Veri Sorgulama (SELECT)**: Tanım. `next()`. Örnek.
- **Veri Güncelleme (UPDATE)**: Tanım. Örnek.
- **Veri Silme (DELETE)**: Tanım. Örnek.
- **Prepared Statements**: Tanım. SQL Injection Koruması. `bindValue()`. Örnek.
- **QSqlTableModel**: Tanım. View ile Entegrasyon. Örnek.

---

### Qt : QMake ile Kapsamlı Qt Projesi
* **Modülleri Dahil Etme**: `QT` değişkeni. Modül Listesi. Örnek.
* **Kaynak Dosyaları**: `RESOURCES`. Örnek.
* **UI Dosyaları**: `FORMS`. Örnek.
* **Çoklu Platform Desteği**: `win32`. `linux`. `macx`. Örnek.

---

### Qt : Test Sistemi
- **Qt Test Modülü**: Tanım. Kurulum. `find_package(Qt6 COMPONENTS Test)`.
- **QTest**: Tanım. Temel Kullanım. Örnek.
- **Test Sınıfı Yazma**: `QObject` Türetme. `private slots`. Örnek.
- **QCOMPARE ve QVERIFY**: Tanım. Örnek.
- **QBENCHMARK**: Tanım. Performans Testi. Örnek.
- **GUI Test**: `QTest::mouseClick`. Örnek.
- **Sinyal Testi**: `QSignalSpy`. Tanım. Örnek.

---

## Unreal Engine

### Unreal Engine : Giriş

* **Unreal Engine Nedir?**: Tanım. Kullanım Alanları (Oyun, Mimari Görselleştirme, Sanal Prodüksiyon/VP, Simülasyon). Neden UE? (Görsel kalite, Blueprint ile hızlı prototipleme, hazır oyun çatısı).
* **Kısa Tarihçesi**: UE1'den UE5'e. Önemli Dönüm Noktaları (UE4 Blueprint & PBR, UE5 Nanite, Lumen, World Partition).
* **Unity ile Karşılaştırma**: Tablo Halinde (Görsel Kalite, Blueprint vs C# İş Akışı, Lisans, Lisans Maliyeti, Mobil/2D/3D Uygunluğu).
* **Lisanslama**: Ücretsiz Kullanım. Royalty Modeli (Güncel şartlar ve istisnalar). Oyun geliri eşikleri ve ticari yayın kuralları.
* **UE5 Kurulumu**:
* **Epic Games Launcher**: Tanım. Kurulum Adımları. Cache/Vault yönetimi.
* **Engine Versiyonu Seçimi**: Tanım. LTS Kavramı. Güncel sürüm vs kararlı sürüm seçimi.
* **Visual Studio Entegrasyonu**: Hangi Bileşenler Kurulmalı? (C++ Blueprint hibrit projelerde motor/plugin derleme için). Rider/VS Code alternatifleri. Örnek.
* **Proje Oluşturma**: Template Seçimi (Third Person, First Person, Top Down, Blank). Blueprint vs C++ (Ne zaman sadece Blueprint, ne zaman hibrit?). Örnek.
* **Editor Arayüzü**:
* **Viewport**: Tanım. Kamera Kontrolü (WASD + Sağ Tık, F ile odaklanma, Snap ayarları). Lit/Unlit/Wireframe/Collision modları. Örnek.
* **Content Browser**: Tanım. Asset Yönetimi. Klasör standartları (`_Game`, `Blueprints`, `Meshes`, `Materials`). Filter ve Collection kullanımı. Örnek.
* **Outliner**: Tanım. Sahne Hiyerarşisi. Folder/Actor gruplama, Attachment, Layer yönetimi. Örnek.
* **Details Panel**: Tanım. Özellik Düzenleme. Transform, Mobility, Override işaretleme, Expose on Spawn. Örnek.
* **Toolbar ve Play Modu**: Tanım. PIE (Play In Editor), Simulate, Standalone, Multiplayer pencere ayarları. Örnek.
* **UE Proje Yapısı**:
* **Klasör Yapısı**: `Content/` (Blueprint ve asset merkezi), `Config/` (`.ini` ayarları), `Saved/` (Log, Backup, Config çıktıları), `Source/` (C++ eklendiğinde), `Binaries/`. Tanım.
* **.uproject Dosyası**: Tanım. İçeriği (EngineAssociation, Modules, Plugins). Örnek.
* **Build.cs Dosyası** *(C++ / Hibrit)*: Tanım. Modül Tanımı. Örnek.
* **Target.cs Dosyası** *(C++ / Hibrit)*: Tanım. Derleme Hedefi. Örnek.



---

### Unreal Engine : Blueprint Temelleri ve Görsel Programlama

* **Blueprint Nedir?**: Tanım. Event-Driven (Olay Güdümlü) Mantık. C++ ile İlişkisi.
* **Blueprint Türleri**: Actor BP, Pawn/Character BP, GameMode BP, Widget BP, Anim BP, Macro Library, Function Library, Interface.
* **Node, Pin ve Veri Tipleri**: Execution Pin (Beyaz) vs Data Pin. Boolean, Integer, Float, Vector, Rotator, Transform, Object Reference, Class Reference.
* **Akış Kontrolü (Flow Control)**: Branch, Sequence, FlipFlop, Gate, DoOnce, ForEachLoop, Delay, Retriggerable Delay.
* **Değişkenler ve Erişim**: Instance Editable (Eye icon), Expose on Spawn, Private, Default Value, Tooltip.
* **Fonksiyonlar, Makrolar ve Pure Node'lar**: Farkları. Local variable kullanımı. Return Node. Ne zaman hangisi?
* **İletişim Desenleri (Blueprint Communication)**:
* **Direct Reference**: Hızlı ama sıkı bağlı (tight coupling) erişim.
* **Casting**: Tip kontrolü ve güvenli erişim. (Neden aşırı Cast performansı/bağımlılığı etkiler?)
* **Blueprint Interface (BPI)**: Ortak sözleşme ile hasar verme, etkileşim (Interact) sistemleri. Örnek.
* **Event Dispatcher (Delegate)**: Olay yayınlama/dinleme (UI güncelleme, görev tamamlama, kapı açma). Örnek.
* **Construction Script**: Editörde yerleştirme anında çalışan mantık (örneğin dizi halinde duvar/lamba dizme, rastgele varyasyon).
* **Debugging ve Hata Ayıklama**: Print String, Breakpoint, Watch Value, Blueprint Debugger, Output Log, Message Log.

---

### Unreal Engine : UE C++ Temelleri *(Blueprint Hibrit Yaklaşımı)*

* **UE C++ Nedir?**: Tanım. Standart C++ ile Farkı. UE Makroları. Blueprint'e temel sınıf (Base Class) yazma mantığı.
* **UCLASS Makrosu**: Tanım. Blueprint'e Açma (`Blueprintable`, `BlueprintType`). Örnek.
* **UPROPERTY Makrosu**: Tanım. Bellek Yönetimi (GC/UObject). Editor'a Açma. Örnek.
* **Specifier'lar**: `EditAnywhere`, `EditDefaultsOnly`, `BlueprintReadWrite`, `BlueprintReadOnly`, `VisibleAnywhere`, `Category`, `meta=(ExposeOnSpawn=true)`. Tablo Halinde.
* **UFUNCTION Makrosu**: Tanım. Blueprint'e Açma. Örnek.
* **Specifier'lar**: `BlueprintCallable`, `BlueprintPure`, `BlueprintImplementableEvent`, `BlueprintNativeEvent`, `CallInEditor`. Tablo Halinde.
* **USTRUCT Makrosu**: Tanım. Blueprint'te veri paketi (Item Data, Stats) oluşturma. Örnek.
* **UENUM Makrosu**: Tanım. Blueprint'te durum/kategori seçimi (WeaponType, GameState). Örnek.
* **Gameplay Tags *(Ek Bilgi)***: `FGameplayTag`. Etiket tabanlı yetenek, hasar ve durum kontrolü. Örnek.
* **Unreal Build Tool (UBT)**: Tanım. Derleme Süreci. Live Coding / Hot Reload. Örnek.
* **Unreal Header Tool (UHT)**: Tanım. Kod Üretimi. `generated.h`. Örnek.
* **UE Temel Tipleri**: `int32`, `float`, `FString`, `FName`, `FText`, `bool`. Tablo Halinde.
* **FString, FName, FText**: Tanım. Farkları. Dönüşümler. Örnek.
* **TArray, TMap, TSet**: Tanım. STL ile Karşılaştırma. Örnek.
> Metodları (`Add`, `AddUnique`, `Find`, `Contains`, `Num`, `Remove`)



---

### Unreal Engine : Actor ve Component Sistemi

* **Actor Nedir?**: Tanım. Sahneye Ekleme. Yaşam Döngüsü. Örnek (Kapı, Pickup, Patlayıcı Varil).
* **BeginPlay() / Event BeginPlay**: Tanım. Başlangıç kurulumları. Örnek.
* **Tick() / Event Tick**: Tanım. `DeltaTime`. Sürekli hareket/takip (mümkünse Timer/Timeline ile kaçınma). Örnek.
* **EndPlay() / Event EndPlay**: Tanım. Temizlik, timer iptali, kayıt. Örnek.
* **Component Nedir?**: Tanım. Actor ile İlişkisi. Kullanım Senaryoları. Actor Component vs Scene Component.
* **USceneComponent**: Tanım. Transform. Root Component. Örnek.
* **UStaticMeshComponent**: Tanım. 3D Mesh Ekleme. Örnek.
* **USkeletalMeshComponent**: Tanım. Animasyonlu Mesh. Örnek.
* **UCameraComponent**: Tanım. Kamera Ekleme. Örnek.
* **UAudioComponent**: Tanım. Ses Ekleme. Örnek.
* **UPointLightComponent**: Tanım. Işık Ekleme. Örnek.
* **Component Oluşturma**: Blueprint'te Add Component ve Inheritance hiyerarşisi. C++'ta `CreateDefaultSubobject()`. `SetupAttachment()`. Örnek.
* **Actor Spawn ve Destroy**: `SpawnActor` / `SpawnActor from Class`. `DestroyActor` / `Destroy()`. Spawn Transform ve Collision Handling. Örnek.
* **Actor Bulma**: `Get Actor of Class`, `Get All Actors of Class`, `FindActor`. Performans notları. Örnek.
* **Özel Actor Sınıfı Yazma**: Adım Adım (Etkileşimli Sandık/Checkpoint BP + opsiyonel C++ Base). Örnek.

---

### Unreal Engine : Pawn, Character ve Controller

* **Pawn Nedir?**: Tanım. Actor ile Farkı. Kontrol Edilebilir Nesne (Drone, Araç, Kamera). Örnek.
* **Character Nedir?**: Tanım. Pawn ile Farkı. Hazır Hareket Sistemi. Örnek.
* **UCharacterMovementComponent**: Tanım. Hız, Yerçekimi, Zıplama, Crouch, WalkSpeed. Örnek.
* **UCapsuleComponent**: Tanım. Çarpışma Kapsülü. Örnek.
* **PlayerController**: Tanım. Input Yönetimi. Pawn ile İlişkisi. Kamera/HUD/Pause menü koordinasyonu. Örnek.
* **AIController**: Tanım. AI Yönetimi. Örnek.
* **GameMode ve GameState**: Tanım. Oyun Kuralları (Spawn, Skor, Win/Lose). Örnek.
* **PlayerState**: Tanım. Oyuncu Verisi (İsim, Skor, Ölüm Sayısı). Örnek.
* **Possession**: `Possess()`. `UnPossess()`. Tanım. Araç binme/inme veya karakter değiştirme. Örnek.

---

### Unreal Engine : Input Yönetimi

* **Input Sistemi**: Tanım. Legacy vs Enhanced Input. Karşılaştırma.
* **Enhanced Input (UE5)**:
* **Input Action (IA)**: Tanım. Value Type (Digital/Bool, Axis1D, Axis2D, Axis3D). Asset Oluşturma. Örnek.
* **Input Mapping Context (IMC)**: Tanım. Tuş Ataması. Modifiers (Deadzone, Negate, Swizzle) ve Triggers. Örnek.
* **BindAction() / IA Event Node'ları**: Tanım. `ETriggerEvent` (Started, Triggered, Completed, Canceled). Örnek.
* **AddMappingContext()**: Tanım. Oyuncu/Context bazlı yükleme (Yürüme IMC vs Araç/Menü IMC). Örnek.
* **Legacy Input** *(Ek Bilgi)*:
* **Axis Mapping**: Tanım. Örnek.
* **Action Mapping**: Tanım. Örnek.
* **BindAxis() ve BindAction()**: Tanım. Örnek.
* **Mouse Input**: `GetMousePosition`, `SetShowMouseCursor`, Input Mode (`GameOnly`, `UIOnly`, `GameAndUI`). Örnek.
* **Gamepad Desteği**: Deadzone, Stick/Trigger ayarları, Force Feedback. Örnek.

---

### Unreal Engine : Collision ve Physics

* **Collision Nedir?**: Tanım. Kullanım Senaryoları (Mermi, Tetik Bölgesi, Duvar).
* **Collision Channel ve Response**: Tanım. `ECC_WorldStatic`, `ECC_Pawn`, Custom Object/Trace Channels. Tablo Halinde.
* **Collision Preset**: Tanım. `BlockAll`, `OverlapAll`, `NoCollision`, `Ragdoll`. Örnek.
* **OnComponentHit**: Tanım. Çarpışma Olayı (Blocking Hit, `Hit Normal`, `Impulse`). Örnek.
* **OnComponentBeginOverlap**: Tanım. Geçiş Olayı (Trigger Zone, Loot toplama). Örnek.
* **Line Trace (Raycast)**:
* **LineTraceSingleByChannel**: Tanım. Parametreler (`Start`, `End`, `TraceChannel`, `ActorsToIgnore`). Örnek.
* **LineTraceMultiByChannel**: Tanım. Parametreler. Örnek.
* **FHitResult / Break Hit Result**: Tanım. İçeriği (`BlockingHit`, `Location`, `Normal`, `HitActor`, `BoneName`). Örnek.
* **Sphere ve Box Trace**: Tanım. Yakın dövüş/alan tarama senaryoları. Örnek.
* **Physics Simulation**: `SetSimulatePhysics()`. Kütle, Sürtünme (Physical Material), Linear/Angular Damping. Örnek.
* **Impulse ve Force**: `AddImpulse()`. `AddForce()`. Patlama/itme farkları. Örnek.
* **PhysicsConstraint**: Tanım. Eklem Simülasyonu (Sarkaç, kapı menteşesi, halat). Örnek.

---

### Unreal Engine : Animasyon

* **Animasyon Sistemi**: Tanım. Genel Bakış.
* **Animation Blueprint (ABP)**: Tanım. Event Graph (değişken okuma) ve AnimGraph (poz üretme). Örnek.
* **AnimInstance**: Tanım. Blueprint/C++ ile Bağlantı (`NativeUpdateAnimation`, `TryGetPawnOwner`). Örnek.
* **State Machine**: Tanım. State ve Transition Kuralları (Idle, Walk, Jump, Fall, Land). Örnek.
* **Blend Space**: Tanım. 1D (Speed) ve 2D (Speed/Direction/Strafe). Hareket Geçişleri. Örnek.
* **Montage**: Tanım. Kullanım Senaryoları (Saldırı kombosu, reload, hit reaction). `PlayAnimMontage()`. Örnek.
* **Skeleton ve Skeletal Mesh**: Tanım. İlişkisi. Retargeting / IK Rig temelleri. Örnek.
* **IK (Inverse Kinematics)**: Tanım. Control Rig ve Full Body IK ile Kullanım (Ayak zemine basma, el silah tutma). Örnek.
* **Root Motion**: Tanım. Etkinleştirme (Animasyonun kapsülü taşıması). Örnek.
* **Notify**: Tanım. Animasyon Olayı (`AnimNotify`, `AnimNotifyState`). Blueprint/C++ ile Bağlama (Hitbox aç/kapa, ayak sesi). Örnek.

---

### Unreal Engine : Yapay Zeka (AI)

* **UE AI Sistemi**: Tanım. Genel Bakış. Kullanım Senaryoları (Devriye, Takip, Saldırı, Gizlilik).
* **NavMesh (Navigation Mesh)**: Tanım. `RecastNavMesh`. Oluşturma (`NavMeshBoundsVolume`, `P` kısayolu). Örnek.
* **AIController ile Hareket**: `MoveToLocation()`. `MoveToActor()`. Acceptance Radius. Örnek.
* **Behavior Tree**: Tanım. Yapısı (Selector, Sequence, Simple Parallel). Kullanım.
* **Task**: Tanım. `ExecuteTask()` / `ReceiveExecuteAI`. Örnek.
* **Decorator**: Tanım. Koşul Kontrolü (Blackboard Based Condition, Cooldown). Örnek.
* **Service**: Tanım. Periyodik Güncelleme (Hedef mesafesi, Line of Sight). Örnek.
* **Blackboard**: Tanım. AI Veri Deposu. Key Tipleri (Object, Vector, Bool, Float, Enum). Örnek.
* **EQS (Environment Query System)**: Tanım. Çevresel Sorgulama (Siper bulma, flank pozisyonu). Örnek.
* **Perception System**: Tanım. `AIPerceptionComponent`. `UAISenseConfig_Sight`. `UAISenseConfig_Hearing`. Örnek.

---

### Unreal Engine : Materyaller ve Shaderlar

* **Material Sistemi**: Tanım. Material Editor. Genel Bakış.
* **Material Expression Nodes**: Tanım. Temel Node'lar (`TextureSample`, `Lerp`, `Multiply`, `Fresnel`, `Panner`). Örnek.
* **Material Instance**: Tanım. Constant Material Instance vs Dynamic Material Instance (Runtime renk/emissive/dissolve). Örnek.
* **Texture**: Tanım. Import. UV Mapping. Packing (ORM: Occlusion, Roughness, Metallic). Örnek.
* **PBR (Physically Based Rendering)**: Tanım. Base Color. Metallic. Roughness. Normal. Örnek.
* **Material Parameter Collection**: Tanım. Global Parametre (Yağmur ıslaklığı, gece/gündüz). Örnek.
* **C++ / Blueprint ile Material Değiştirme**: `SetMaterial()`. `CreateDynamicMaterialInstance()`. Örnek.
* **Post Process Material**: Tanım. Ekran Efektleri (Outline, Damage Vignette, Thermal Vision). Örnek.

---

### Unreal Engine : Görsel Efektler (Niagara) *(Ek Bilgi)*

* **Niagara Sistemi**: Tanım. Cascade'den Farkları. Oyun içi kullanım senaryoları.
* **Emitter ve System**: Tanım. Spawn, Initialize, Update, Render aşamaları. Örnek.
* **Blueprint ile Tetikleme**: `SpawnSystemAtLocation`, `SpawnSystemAttached`. Parameter binding. Örnek.

---

### Unreal Engine : UI (UMG - Unreal Motion Graphics)

* **UMG Nedir?**: Tanım. Widget Blueprint. Kullanım Senaryoları (HUD, Menü, Envanter, Diyalog).
* **Widget Blueprint Oluşturma**: Tanım. Designer ve Graph. Örnek.
* **Temel UI Widget'ları**: `Text`, `Button`, `Image`, `ProgressBar`, `ScrollBox`, `Border`, `Canvas Panel` vs `Overlay`/`Vertical Box`. Örnek.
> Her Widget'ın Temel Metodları (`SetText`, `SetPercent`, `SetVisibility`, `OnClicked`)


* **Anchor ve Alignment**: Tanım. Responsive UI (Farklı çözünürlük ve en-boy oranları). Örnek.
* **CommonUI *(Ek Bilgi)***: Tanım. Gamepad/Klavye/Platform odaklı menü ve input routing altyapısı. Örnek.
* **UUserWidget**: Tanım. Blueprint/C++ ile Widget Yazma. Örnek.
* **UPROPERTY ile Widget Bağlama**: `BindWidget`, `BindWidgetOptional`. Tanım. Örnek.
* **Widget Oluşturma ve Gösterme**: `CreateWidget()`. `AddToViewport()`. Z-Order yönetimi. Örnek.
* **Widget'ı Kaldırma**: `RemoveFromParent()`. Örnek.
* **Data Binding**: Tanım. `Bind` Fonksiyonları ve Event tabanlı güncelleme (performans farkı). Örnek.
* **HUD Sınıfı**: Tanım. `AHUD`. `DrawHUD()` ve debug çizimleri. Örnek.
* **Animasyon**: UMG Animasyonu (`PlayAnimation`). Blueprint/C++ ile Tetikleme. Örnek.

---

### Unreal Engine : Ses (Audio)

* **UE Audio Sistemi**: Tanım. Genel Bakış. Sound Class ve Mix mantığı.
* **Sound Wave**: Tanım. Import. Compression ayarları. Örnek.
* **Sound Cue**: Tanım. Node Tabanlı Ses Tasarımı (Random, Modulator, Mixer). Örnek.
* **Sound Attenuation**: Tanım. Mesafeye Göre Ses (Falloff, Spatialization, Occlusion). Örnek.
* **UAudioComponent**: Tanım. Örnek.
* **PlaySound2D ve PlaySoundAtLocation**: Tanım. Farkları. Örnek.
* **MetaSound** *(UE5)*: Tanım. Prosedürel Ses (Adım sesi varyasyonu, silah katmanlama, dinamik pitch). Örnek.
* **Blueprint / C++ ile Ses Kontrolü**: `UGameplayStatics::PlaySound2D`, `PlaySoundAtLocation`. Örnek.

---

### Unreal Engine : Seviye ve Dünya Yönetimi

* **Level Nedir?**: Tanım. Persistent Level. Sub-Level. Örnek.
* **World Partition *(UE5)***: Tanım. Grid tabanlı açık dünya yönetimi, Data Layers, HLOD. Örnek.
* **World Composition**: Tanım. Büyük Dünyalar (Eski iş akışı ve kullanım notları). Örnek.
* **Level Streaming**: Tanım. `LoadStreamLevel`. `UnloadStreamLevel`. Örnek.
* **World Settings**: Tanım. GameMode Override. Yerçekimi. Kill Z. Örnek.
* **Actor'ü Levelden Yükleme**: `SpawnActor`. Blueprint Referansı / Soft Reference. Örnek.
* **Persistent ve Geçici Veriler**: Tanım. GameInstance vs GameMode vs Level Blueprint. Kullanım Senaryoları.
* **Level Geçişi**: `OpenLevel()`. `UGameplayStatics::OpenLevel`. Seamless travel notları. Örnek.

---

### Unreal Engine : Veri Yönetimi ve Save Sistemi

* **SaveGame Nedir?**: Tanım. Kullanım Senaryoları (Ayarlar, İlerleme, Checkpoint).
* **USaveGame**: Tanım. Türetme. UPROPERTY ile Veri Saklama. Örnek.
* **SaveGameToSlot()**: Tanım. Async kaydetme ile donma önleme. Örnek.
* **LoadGameFromSlot()**: Tanım. Örnek.
* **DoesSaveGameExist()**: Tanım. Örnek.
* **DataTable**: Tanım. CSV/JSON'dan Veri Yükleme (Silah, Item, Diyalog tabloları). Blueprint/C++ ile Erişim. Örnek.
* **Data Asset**: Tanım. `UPrimaryDataAsset`. Asset Manager ve Soft Reference kullanımı. Örnek.
* **Config Dosyaları**: `GConfig`. `.ini` Dosyası Okuma/Yazma. Örnek.

---

### Unreal Engine : Çoğaltma ve Ağ (Replication & Networking)

* **UE Ağ Mimarisi**: Tanım. Server-Client Modeli. Network Relevancy ve Priority. Genel Bakış.
* **Replication Nedir?**: Tanım. `bReplicates`. Actor ve Component replikasyonu. Örnek.
* **UPROPERTY Replication**: `Replicated`. `ReplicatedUsing`. Örnek.
* **GetLifetimeReplicatedProps()**: Tanım. `DOREPLIFETIME` ve `DOREPLIFETIME_CONDITION`. Örnek.
* **RPC (Remote Procedure Call)**:
* **Server RPC**: `Run on Server` / `UFUNCTION(Server, Reliable)`. Örnek.
* **Client RPC**: `Run on Owning Client` / `UFUNCTION(Client, Reliable)`. Örnek.
* **Multicast RPC**: `Multicast` / `UFUNCTION(NetMulticast, Unreliable)`. Örnek.
* **HasAuthority() / Switch Has Authority**: Tanım. Server/Client Kontrolü. Örnek.
* **OnRep Fonksiyonları**: Tanım. Değişken Değişince Tetikleme (Can barı, kozmetik efekt). Örnek.
* **GameState ve PlayerState Replication**: Tanım. Örnek.
* **Listen Server vs Dedicated Server**: Farkları. Tablo Halinde.

---

### Unreal Engine : Performans ve Optimizasyon

* **Profiling Araçları**: Tanım. `stat fps`. `stat unit`. `stat slate`. `stat game`. Örnek.
* **Unreal Insights**: Tanım. Trace toplama ve CPU/Frame analizi. Örnek.
* **GPU Profiler**: Tanım. `ProfileGPU` (`Ctrl+Shift+,`). Örnek.
* **LOD (Level of Detail)**: Tanım. Static Mesh LOD. Skeletal Mesh LOD. Örnek.
* **Culling**: Tanım. Frustum Culling. Occlusion Culling. Distance Culling. Örnek.
* **Tick Optimizasyonu**: `PrimaryActorTick.bCanEverTick`. `SetActorTickInterval`. Timer/Timeline alternatifi. Örnek.
* **Blueprint Optimizasyonu**: Tick'ten kaçınma, gereksiz Cast azaltma, Blueprint Nativization/C++'a taşıma kriterleri. Örnek.
* **Object Pooling**: Tanım. Kullanım Senaryoları (Mermi, hasar yazısı, efekt). Örnek.
* **Instanced Static Mesh**: Tanım. `UInstancedStaticMeshComponent` ve `HierarchicalInstancedStaticMesh`. Örnek.
* **Nanite** *(UE5)*: Tanım. Virtualized Geometry. Kullanım ve kısıtlar (Masked/Translucent/Skeletal istisnaları). Örnek.
* **Lumen** *(UE5)*: Tanım. Global Illumination. Performans Ayarları (Hardware vs Software Ray Tracing). Örnek.
* **Memory Profiler**: Tanım. Bellek Sızıntısı Tespiti, Texture Streaming Pool analizi. Örnek.

---

### Unreal Engine : Paketleme ve Dağıtım

* **Build Konfigürasyonları**: Development. Shipping. Debug. Tablo Halinde.
* **Platform Seçimi**: Windows. Linux. Android. iOS. Konsol. Örnek.
* **Packaging Settings**: Tanım. Project Settings (Maps & Modes, List of maps to include in a packaged build). Örnek.
* **Cook İşlemi**: Tanım. Asset Dönüştürme ve kullanılmayan içerik ayıklama. Örnek.
* **Windows'a Paketleme**: Adım Adım. Örnek.
* **Android'e Paketleme**: SDK/NDK Kurulumu. APK/AAB. Örnek.
* **Otomasyon**: `RunUAT.bat`. Build Pipeline. Örnek.

---

### Sonsöz
- **Bu Dokümantasyonda Ne Öğrendik**
- **İlerki Projeler**
- **Diğer Data's Books Dökümantasyonları**
- **Özel Teşekkürler**

---
