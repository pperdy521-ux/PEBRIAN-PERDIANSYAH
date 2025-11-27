# PEBRIAN-PERDIANSYAH
Aplikasi bilangan
nilai_tempat = [
    "satuan", "puluhan", "ratusan", "ribuan",
    "puluh ribu", "ratus ribu", "juta",
    "puluh juta", "ratus juta", "miliar",
    "puluh miliar", "ratus miliar", "triliun"
]

def tentukan_nilai_tempat(angka):
    angka_str = str(angka)

    print(f"\nAnda memasukkan bilangan {angka} dimana:")

    panjang = len(angka_str)

    for i, digit in enumerate(angka_str):
        posisi = panjang - 1 - i  
        nama_tempat = nilai_tempat[posisi]

        print(f"{digit} merupakan {nama_tempat}")

while True:
    user_input = input("Masukkan bilangan: ")

    if user_input.isdigit():
        tentukan_nilai_tempat(int(user_input))
        break
    else:
        print("Input tidak valid! Masukkan hanya angka.\n")
