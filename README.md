# Rolos
## Ringkasan Proyek Rolos adalah smart contract yang berfungsi sebagai sistem token ERC20 dengan tambahan modul staking.  Namun, ditemukan beberapa kelemahan yang dapat menyebabkan hilangnya aset pengguna.  ## Bug Ditemukan 1. Fungsi `transfer()` tidak melakukan pengecekan saldo pengirim sebelum transfer. 2. Fungsi `stake()`
