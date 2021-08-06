### Botumu nasıl başlatacağım?
- `node index.js` komutu ile.

### Nasıl Komutları Yayınlayacağım?
- Global olarak yayınlamak için `node loadcommands.js global` komutunu kullanabilirsiniz.
- Sadece bir sunucuya yayınlamak için `node loadcommands.js guild <guildId>` komutunu kullanabilirsiniz.

### Yayınladığım komutları nasıl temizleyeceğim?
- Global olarak temizlemek için `node loadcommands.js global clear` komutunu kullanabilirsiniz.
- Sadece bir sunucudaki bütün komutları kaldırmak istiyorsanız `node loadcommands.js guild <guildId> clear` komutunu kullanabilirsiniz.

### Global Değişkenler neler?
- `global.commands`: Bütün altyapıya yüklü olan komutların tutulduğu Discord.js Collection objesi.
- `global.events`: Bütün altyapıya yüklü olan olayların tutulduğu Discord.js Collection objesi.
- `global.client`: Normal Discord.js Client objesi.
- `global.config`: Altyapının bütün ayarlarının tutulduğu config objesi.