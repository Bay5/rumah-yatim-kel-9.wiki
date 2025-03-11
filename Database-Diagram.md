# Database Diagram
## Berikut merupakan database diagram : 
![ERD](https://github.com/Bay5/rumah-yatim-kel-9/blob/main/images/ERD.png)

## Relasi Database

### One-to-Many (1:M)

1. users → bookmark
Satu user bisa memiliki banyak bookmark, tapi satu bookmark hanya dimiliki oleh satu user.

2. users → donation
Satu user bisa melakukan banyak donasi, tapi satu donasi hanya dilakukan oleh satu user.

3. rumah_yatim → bookmark
Satu rumah_yatim bisa dibookmark oleh banyak users, tapi satu bookmark hanya terkait dengan satu rumah_yatim.

4. rumah_yatim → donation
Satu rumah_yatim bisa menerima banyak donasi, tapi satu donasi hanya ditujukan untuk satu rumah_yatim.

### Many-to-One (M:1)
1. bookmark → users
Banyak bookmark dimiliki oleh satu user.

2. bookmark → rumah_yatim
Banyak bookmark terkait dengan satu rumah_yatim.

3. donation → users
Banyak donasi dilakukan oleh satu user.

4. donation → rumah_yatim
Banyak donasi ditujukan untuk satu rumah_yatim.

### Many-to-Many (M:M)

1. users ↔ rumah_yatim (melalui bookmark)
Seorang user bisa membookmark banyak rumah_yatim, dan satu rumah_yatim bisa dibookmark oleh banyak users.

2. users ↔ rumah_yatim (melalui donation)
Seorang user bisa berdonasi ke banyak rumah_yatim, dan satu rumah_yatim bisa menerima donasi dari banyak users.

## Tools
dbdiagram.io