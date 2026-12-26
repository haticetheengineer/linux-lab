# Linux Komut Labı

Linux komutlarını tarayıcıda, uygulayarak öğreten Türkçe ders sitesi. Solda konu anlatımı ve görevler, sağda komutların yazıldığı simüle bir terminal bulunur. Görevler otomatik kontrol edilir.

**Canlı sayfa:** https://haticetheengineer.github.io/linux-lab/

## Özellikler

- 17 ders, 71 uygulamalı görev
- Kurulum ve üyelik gerektirmez
- Her görev için ipucu ve çözüm
- İngilizce hata mesajlarının altında Türkçe açıklama
- Tab ile tamamlama ve ok tuşlarıyla komut geçmişi
- Basit bir `nano` düzenleyicisi ve bash betiği çalıştırma
- Tüm komutları toplayan komut özeti
- Dersi anlatan kişi için notlar
- Telefon ve bilgisayar uyumu, açık ve koyu tema

## Dersler

| Bölüm | Konular |
|---|---|
| Temeller | Terminalle tanışma, dosyaları listeleme, dizinler arasında gezinme |
| Dosyalar | Oluşturma, kopyalama, taşıma, silme, okuma |
| Metinle çalışmak | Yönlendirme, `grep` ve `find`, borular |
| Sistem | İzinler, kullanıcılar ve `sudo`, süreçler, `apt`, ağ, disk ve bellek |
| Otomasyon | `tar` ile arşivleme, ilk bash betiği, final görevi |

Final görevinde öğrenci, bir sunucunun giriş kayıtlarını inceleyerek sürekli yanlış parola deneyen IP adresini bulur.

## Kullanım

Canlı sayfayı aç ya da `index.html` dosyasını indirip tarayıcıda çalıştır. İnternet bağlantısı yalnızca yazı tipleri için kullanılır.

## Sınırlar

- Terminal gerçek bir Linux sistemi değil, JavaScript ile yazılmış bir simülasyondur. Komutlar bilgisayardaki dosyalara erişmez.
- `vim`, `ssh` ve betiklerde `if`, `for`, `while` desteklenmez.
- `ping` ve `apt` gerçek ağa bağlanmaz.
- İlerleme yalnızca kullanılan tarayıcıda saklanır.

## Teknik

Tek dosyadan oluşur: `index.html`. HTML, CSS ve JavaScript ile yazılmıştır; kütüphane ve derleme adımı yoktur.

Dersler dosyadaki `DERS` dizisinde tanımlıdır. Bir görev şu biçimdedir:

```js
['Görev metni', 'İpucu', 'örnek çözüm', c => c.code === 0 && /^pwd$/.test(c.line)]
```

Son öğe, görevin tamamlanıp tamamlanmadığını kontrol eden fonksiyondur.
