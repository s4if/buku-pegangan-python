# Pemrograman Berorientasi Objek (OOP) di Python

## Pendahuluan

Dalam bab-bab sebelumnya, kita telah menulis program dengan pendekatan **prosedural/fungsional** — program dibangun dari fungsi-fungsi yang mengolah data. Pendekatan ini bekerja baik untuk program kecil, tetapi saat program semakin besar dan kompleks, kita membutuhkan cara yang lebih terstruktur untuk mengorganisir kode.

**Object-Oriented Programming (OOP)** memandang program sebagai kumpulan **objek** yang saling berinteraksi. Setiap objek:

- Memiliki **data** (disebut _attribute_ atau _property_)
- Memiliki **perilaku** (disebut _method_)

Pendekatan ini lebih alami karena merepresentasikan cara kita memandang dunia — segala sesuatu adalah objek dengan sifat dan kemampuan tertentu. Bayangkan sebuah game: hero punya HP dan ATK, monster bisa menyerang, dan weapon bisa dipakai. Semua itu adalah objek yang berinteraksi satu sama lain.

## Mengapa OOP? Sebuah Ilustrasi

Mari bandingkan pendekatan prosedural vs OOP untuk kasus sederhana: membuat karakter game.

### Pendekatan Prosedural

```python
# Data terpisah dari fungsi
hero = {
    "nama": "Arif",
    "hp": 100,
    "atk": 20
}
enemy = {
    "nama": "Goblin",
    "hp": 50,
    "atk": 10
}

def attack(attacker, target):
    target["hp"] -= attacker["atk"]
    print(f"{attacker['nama']} menyerang {target['nama']}!")

def is_alive(character):
    return character["hp"] > 0

attack(hero, enemy)
print(is_alive(enemy))
```

**Masalah:** Data dan fungsi terpisah. `hero` dan `enemy` hanyalah dictionary biasa yang bisa diubah dari mana saja. Fungsi `attack` tidak "tahu" bahwa ia milik sebuah karakter — ia bisa dipakai untuk menyerang dictionary mana pun, bahkan yang bukan karakter sekalipun.

### Pendekatan OOP

```python
class Hero:
    def __init__(self, nama, hp, atk):
        self.nama = nama
        self.hp = hp
        self.atk = atk

    def attack(self, target):
        target.hp -= self.atk
        print(f"{self.nama} menyerang {target.nama}!")

    def is_alive(self):
        return self.hp > 0

# Menggunakan kelas
hero = Hero("Arif", 100, 20)
goblin = Hero("Goblin", 50, 10)

hero.attack(goblin)
print(goblin.is_alive())
```

Data dan fungsi sekarang **bersatu dalam satu objek**. `hero` punya `hp` sendiri dan cara menyerangnya sendiri. Lebih rapi, lebih jelas kepemilikannya.

## Konsep Dasar OOP

### Kelas dan Objek

**Kelas** (_class_) adalah cetak biru (blueprint) untuk membuat objek. **Objek** adalah instance (perwujudan konkret) dari kelas.

> **Analogi:** Kelas adalah resep kue. Objek adalah kue yang dibuat dari resep tersebut. Satu resep bisa menghasilkan banyak kue.

```python
class Hero:
    def __init__(self, nama, hp, atk):
        self.nama = nama
        self.hp = hp
        self.atk = atk

    def greet(self):
        return f"Halo, aku {self.nama} dengan HP {self.hp} dan ATK {self.atk}"

# Membuat objek (instance)
hero1 = Hero("Arif", 100, 20)
hero2 = Hero("Nadia", 80, 25)

print(hero1.greet())  # Halo, aku Arif dengan HP 100 dan ATK 20
print(hero2.greet())  # Halo, aku Nadia dengan HP 80 dan ATK 25
```

- `__init__` adalah **constructor** — dipanggil otomatis saat objek dibuat
- `self` merujuk pada objek itu sendiri (mirip `this` di bahasa lain)
- `nama`, `hp`, `atk` adalah **attribute** (data objek)
- `greet` adalah **method** (fungsi yang dimiliki objek)

### Attribute vs Method

**Attribute** adalah data yang dimiliki sebuah objek — nilainya bisa dibaca dan diubah. **Method** adalah fungsi yang melekat pada objek — perilaku atau aksi yang bisa dilakukan objek tersebut.

Cara mudah membedakannya:

- **Attribute** menjawab pertanyaan _"objek ini tahu apa?"_ → `nama`, `hp`, `atk`, `damage`
- **Method** menjawab pertanyaan _"objek ini bisa apa?"_ → `attack()`, `heal()`, `upgrade()`

Perhatikan juga cara aksesnya: attribute ditulis **tanpa kurung** (`sword.damage`), sedangkan method **dengan kurung** (`sword.upgrade()`) karena ia adalah pemanggilan fungsi.

```python
class Weapon:
    def __init__(self, nama, damage):
        self.nama = nama          # attribute
        self.damage = damage      # attribute

    def upgrade(self):            # method
        self.damage += 5
        return f"{self.nama} ditingkatkan! Damage sekarang {self.damage}"

sword = Weapon("Excalibur", 30)
print(f"{sword.nama}: damage {sword.damage}")
print(sword.upgrade())   # Excalibur ditingkatkan! Damage sekarang 35
print(sword.upgrade())   # Excalibur ditingkatkan! Damage sekarang 40
```

## Inheritance (Pewarisan)

Inheritance memungkinkan kita membuat kelas baru yang **mewarisi** attribute dan method dari kelas yang sudah ada. Ini menghindari duplikasi kode.

```python
class Character:
    """Kelas dasar untuk semua karakter game"""
    def __init__(self, nama, hp, atk):
        self.nama = nama
        self.hp = hp
        self.atk = atk

    def attack(self, target):
        target.hp -= self.atk
        print(f"{self.nama} menyerang {target.nama}! (-{self.atk} HP)")

    def is_alive(self):
        return self.hp > 0

# Kelas turunan: Hero mewarisi semua dari Character
class Hero(Character):
    """Pemain utama — punya potion penyembuh"""
    def __init__(self, nama, hp, atk, potion=3):
        super().__init__(nama, hp, atk)  # Panggil constructor parent
        self.potion = potion

    def heal(self):
        if self.potion > 0:
            self.hp += 30
            self.potion -= 1
            print(f"{self.nama} memakai potion! HP sekarang {self.hp}")
        else:
            print(f"{self.nama} kehabisan potion!")

# Kelas turunan: Monster juga mewarisi dari Character
class Monster(Character):
    """Musuh yang dikalahkan pemain — memberi EXP"""
    def __init__(self, nama, hp, atk, exp=10):
        super().__init__(nama, hp, atk)
        self.exp = exp
```

`Hero` dan `Monster` **tidak perlu menulis ulang** kode `attack()` dan `is_alive()` — mereka mewarisinya dari `Character`. Mereka hanya menambahkan hal khusus masing-masing: `heal()` untuk Hero, dan `exp` untuk Monster.

## Polymorphism (Polimorfisme)

Polymorphism berarti "banyak bentuk". Method dengan nama yang sama bisa berperilaku berbeda di kelas yang berbeda.

```python
class Goblin(Monster):
    """Goblin kecil tapi lincah — menyerang 2 kali cepat"""
    def attack(self, target):
        total = 0
        for _ in range(2):
            target.hp -= self.atk // 2
            total += self.atk // 2
        print(f"{self.nama} menyerang cepat 2x! Total {total} damage!")

class Naga(Monster):
    """Naga besar — menyembur api dengan damage ganda"""
    def attack(self, target):
        damage = self.atk * 2
        target.hp -= damage
        print(f"{self.nama} menyembur api! {damage} damage!")

# Polymorphism: fungsi ini bisa menerima Goblin ATAU Naga
def fight(enemy, hero):
    """Fungsi ini tidak peduli jenis monster apa — cukup panggil attack()"""
    enemy.attack(hero)

# Buat objek dari kelas berbeda
hero = Hero("Arif", 100, 20)
goblin = Goblin("Goblin", 40, 10)
naga = Naga("Naga", 120, 25)

# Panggil dengan interface yang sama, hasilnya berbeda
fight(goblin, hero)   # Goblin menyerang cepat 2x! Total 10 damage!
fight(naga, hero)     # Naga menyembur api! 50 damage!
```

Kedua monster punya method `attack()`, tapi implementasinya berbeda. Fungsi `fight` tidak perlu tahu detailnya — cukup panggil `.attack()`, dan setiap monster akan berperilaku sesuai jenisnya.

## Abstraction (Abstraksi)

Abstraction menyembunyikan detail implementasi dan hanya menampilkan fungsionalitas esensial. Python mendukung abstraction melalui **abstract base class**:

```python
from abc import ABC, abstractmethod

class Character(ABC):
    """Kelas abstrak untuk karakter — tidak bisa dibuat objek langsung"""

    def __init__(self, nama, hp, atk):
        self.nama = nama
        self.hp = hp
        self.atk = atk

    @abstractmethod
    def attack(self, target):
        """Semua child class HARUS implementasi method ini"""
        pass

    def is_alive(self):
        return self.hp > 0

class Hero(Character):
    def attack(self, target):
        target.hp -= self.atk
        print(f"{self.nama} menebas {target.nama}!")

# enemy = Character("X", 100, 10)  # ERROR! Tidak bisa instansiasi kelas abstrak
arif = Hero("Arif", 100, 20)      # OK, Hero mengimplementasikan attack()
```

Kelas abstrak `Character` memaksa semua turunannya untuk mengimplementasikan `attack()`. Ini menjamin setiap karakter pasti tahu cara menyerang dengan caranya sendiri — tidak ada karakter "kosong" tanpa perilaku.

## Studi Kasus: Sistem Pertarungan dengan OOP

Mari buat sistem pertarungan lengkap yang menggabungkan semua pilar OOP:

```python
from abc import ABC, abstractmethod
import random
import time

# === Kelas Abstrak ===
class Character(ABC):
    def __init__(self, nama, hp, atk):
        self.nama = nama
        self.hp = hp
        self.atk = atk

    @abstractmethod
    def attack(self, target):
        """Implementasi spesifik untuk tiap jenis karakter"""
        pass

    def is_alive(self):
        return self.hp > 0

    def status(self):
        return f"{self.nama} (HP: {self.hp})"

# === Kelas Turunan: Hero ===
class Hero(Character):
    def __init__(self, nama, hp=100, atk=20):
        super().__init__(nama, hp, atk)
        self.potion = 3
        self.exp = 0

    def attack(self, target):
        damage = self.atk + random.randint(5, 35)   # varian damage tiap serangan
        target.hp -= damage
        print(f"  {self.nama} menebas {target.nama}! (-{damage} HP)")

    def heal(self):
        if self.potion > 0:
            self.hp += 30
            self.potion -= 1
            print(f"  {self.nama} memakai potion! HP +30 (sisa {self.potion})")
        else:
            print(f"  {self.nama} kehabisan potion!")

    def gain_exp(self, jumlah):
        self.exp += jumlah
        print(f"  {self.nama} mendapat {jumlah} EXP! (Total: {self.exp})")

# === Kelas Turunan: Monster dasar ===
class Monster(Character):
    def __init__(self, nama, hp, atk, exp):
        super().__init__(nama, hp, atk)
        self.exp = exp

    def attack(self, target):
        # Perilaku default — biasanya di-override oleh subclass
        target.hp -= self.atk
        print(f"  {self.nama} menyerang {target.nama}! (-{self.atk} HP)")

# === Jenis Monster (polymorphism) ===
class Goblin(Monster):
    def __init__(self):
        super().__init__("Goblin", hp=40, atk=8, exp=5)

    def attack(self, target):
        total = 0
        for _ in range(2):
            target.hp -= self.atk // 2
            total += self.atk // 2
        print(f"  {self.nama} mencakar cepat 2x! (Total -{total} HP)")

class Orc(Monster):
    def __init__(self):
        super().__init__("Orc", hp=80, atk=15, exp=15)

    def attack(self, target):
        target.hp -= self.atk
        print(f"  {self.nama} menghantam {target.nama}! (-{self.atk} HP)")

class Naga(Monster):
    def __init__(self):
        super().__init__("Naga", hp=120, atk=25, exp=50)

    def attack(self, target):
        damage = self.atk * 2
        target.hp -= damage
        print(f"  {self.nama} menyembur api! (-{damage} HP)")

# === Factory Function (pola umum di OOP) ===
def spawn_enemy(tipe):
    jenis = {
        "goblin": Goblin,
        "orc": Orc,
        "naga": Naga,
    }
    kelas = jenis.get(tipe)
    if kelas is None:
        raise ValueError(f"Tipe enemy '{tipe}' tidak dikenal")
    return kelas()

# === Mesin Pertarungan ===
def battle(hero, enemy):
    print(f"\n=== {hero.status()} vs {enemy.status()} ===")
    giliran = 0
    while hero.is_alive() and enemy.is_alive():
        if giliran % 2 == 0:
            hero.attack(enemy)
        else:
            enemy.attack(hero)
        time.sleep(0.5)   # jeda antar-aksi biar dramatis
        giliran += 1

    if hero.is_alive():
        print(f"=== {hero.nama} menang! ===")
        hero.gain_exp(enemy.exp)
        return True
    print(f"=== {hero.nama} gugur... Game Over! ===")
    return False

# === Penggunaan ===
if __name__ == "__main__":
    hero = Hero("Arif")

    for stage, tipe in enumerate(["goblin", "orc", "naga"], start=1):
        print(f"\n--- Stage {stage} ---")
        time.sleep(0.8)   # jeda sebelum pertarungan dimulai
        enemy = spawn_enemy(tipe)
        menang = battle(hero, enemy)
        if not menang:
            break
        hero.heal()

    print(f"\nStatus akhir: {hero.status()} | EXP: {hero.exp}")
```

Hero kini punya **varian damage** lewat `random.randint(5, 35)` — tiap serangan menghasilkan damage antara 25 sampai 60, sehingga pertarungan jadi tidak terprediksi dan peluang Hero untuk memenangkan seluruh stage sekitar 50%. Sementara itu, `time.sleep()` memberi jeda kecil antar-aksi dan antar-stage agar output terbaca seperti pertarungan sungguhan, bukan sekadar deretan teks yang muncul seketika.

## Kelebihan dan Kelemahan OOP

### Kelebihan

- **Modularitas**: Kode terpecah menjadi objek independen
- **Reusability**: Inheritance menghindari duplikasi kode
- **Maintainability**: Perubahan di satu kelas tidak selalu memengaruhi kelas lain
- **Pemodelan alami**: Lebih mudah memetakan entitas dunia nyata (karakter, musuh, item) menjadi kode

### Kelemahan

- **Learning curve**: Konsep OOP perlu waktu untuk dipahami
- **Overhead**: Untuk program sangat sederhana, OOP bisa berlebihan
- **Kompleksitas desain**: Perlu merancang hierarki kelas dengan baik

## Kapan Menggunakan OOP?

Gunakan OOP ketika:

- Program memiliki banyak entitas berbeda dengan perilaku mirip (karakter game, entitas aplikasi, data processor)
- Kode akan dikembangkan dalam jangka panjang
- Ada beberapa developer yang bekerja bersama
- Kamu ingin membangun library atau tool yang reusable

Tetap gunakan pendekatan fungsional ketika:

- Program sederhana (kurang dari 200 baris)
- Hanya ada satu alur logika
- Membuat skrip sekali pakai

## Kesimpulan

Dalam bab ini kita telah mempelajari tiga pilar OOP:

1. **Inheritance** — Pewarisan attribute/method dari kelas induk ke kelas anak
2. **Polymorphism** — Method dengan nama sama, perilaku berbeda
3. **Abstraction** — Menyembunyikan detail dan hanya menampilkan interface

Studi kasus yang kita bangun (sistem pertarungan Hero vs Monster) menunjukkan bagaimana OOP bekerja di praktik. `Character` sebagai cetak biru abstrak, `Hero` dan `Monster` yang mewarisi sifat dasarnya, lalu `Goblin`, `Orc`, dan `Naga` yang masing-masing punya cara menyerang unik — semuanya bisa bertarung lewat satu interface yang sama. Pola yang persis sama dipakai di game nyata, aplikasi, maupun tool industri.

## Latihan

1. Buat kelas abstrak `Weapon` dengan method `pakai(target)`, lalu buat kelas turunan `Sword` (damage tinggi) dan `Bow` (damage sedang tapi bisa menyerang 2 musuh sekaligus)
2. Tambahkan kelas monster baru, misalnya `Boss` yang mewarisi `Monster`, dengan HP besar dan serangan khusus
3. Buat kelas `ArenaManager` yang menjalankan beberapa pertarungan beruntun dan mencatat jumlah kemenangan serta total EXP
4. Tambahkan error handling pada method `attack()` — karakter yang HP-nya sudah 0 tidak boleh menyerang (lempar exception atau abaikan dengan pesan)
5. Buat sistem plugin sederhana: jenis monster baru bisa didaftarkan ke `spawn_enemy`/`ArenaManager` tanpa mengubah kode fungsi manajernya
