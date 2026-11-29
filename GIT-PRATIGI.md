# Bu fork’ta pull request pratiği

Bu örnek, bir kısa belge değişikliğinin commit’ten pull request’e nasıl taşındığını gösterir.

1. Fork’u klonladıktan sonra `git remote -v` ile `origin` adresini kontrol et.
2. `git switch -c docs/ornek-degisiklik` ile düzenleme için yeni bir dal aç.
3. `git diff` ile değişikliği incele. Dosyayı `git add` ile seçip kısa bir mesajla commit’le.
4. `git push -u origin docs/ornek-degisiklik` ile dalı kendi fork’una gönder.
5. GitHub’da PR açarken hem kaynak hem hedef depo olarak `goktugekin/pycubrid`’i seç. Hedef dal olarak bu pratik için ayrılan `pr-pratigi` dalını kullan.
6. Birleştirmeden önce **Files changed** sekmesindeki değişikliği ve PR başlığındaki hedef dalı kontrol et.
