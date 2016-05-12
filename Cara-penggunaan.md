### Master file
* gunakan ```sitemaster.html``` untuk halaman **list**, **input** dan **detail**
* gunakan ```popupmaster.html``` untuk halaman **popup**

### Penamaan CSS
* nama class dan id dengan prefix ```own_``` menandakan berasal dari internal
* nama class dan id dengan tanda **dash**, misal ```.col-xs-12``` menandakan berasal dari eksternal
* gunakanlah nama class dan id dengan tanda **underscore**, misal ```#table_print``` untuk menandakan dari internal

### CSS dan LESS
* semua file ```.css``` dan ```.less``` yang dibuat oleh pihak internal berada dalam folder ```amn/css/```
* semua class dan id dengan prefix ```own_``` terletak dalam file ```general0(n).less``` n = 1,2,3,..
* css yang berasal dari bootstrap di **override** dalam file ```bootstrap-theme0(n).css``` n = 1,2,3,..
* semua class dan id yang berhubungan dengan **styling table** terletak dalam file ```table0(n).less``` n = 1,2,3,..

### Best practice
* jangan gunakan tag html dan atribute yang sudah deprecated
* gunakanlah standar tag HTML5 - documentation: http://www.w3schools.com/html/html5_intro.asp
* jika ingin menambah **css** class dan id, tempatkan dalam file ```general0(n).less``` n = 1,2,3,..
* jika ingin menambah **css** class dan id  yang berhubungan dengan **styling table**, tempatkan dalam file ```table0(n).less``` n = 1,2,3,..
* jika ada perubahan pada semua file ```.less``` cukup compile file ```master.less```