### Botumu nasıl başlatacağım?
- `node index.js` komutu ile.

### Nasıl İnteraksiyonları Yayınlayacağım?
- Global olarak yayınlamak için `node publishInteractions.js global` komutunu kullanabilirsiniz.
- Sadece bir sunucuya yayınlamak için `node publishInteractions.js guild <guildId>` komutunu kullanabilirsiniz.

### Yayınladığım İnteraksiyonları nasıl temizleyeceğim?
- Global olarak temizlemek için `node publishInteractions.js global clear` komutunu kullanabilirsiniz.
- Sadece bir sunucudaki bütün komutları kaldırmak istiyorsanız `node publishInteractions.js guild <guildId> clear` komutunu kullanabilirsiniz.

### Global Değişkenler neler?
- `Underline.interactions`: Bütün altyapıya yüklü olan interaksiyonların tutulduğu Discord.js Collection objesi.
- `Underline.events`: Bütün altyapıya yüklü olan olayların tutulduğu Discord.js Collection objesi.
- `Underline.client`: Normal Discord.js Client objesi.
- `Underline.config`: Altyapının bütün ayarlarının tutulduğu config objesi.