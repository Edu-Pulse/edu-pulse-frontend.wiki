# Components Usage Guide

## Introduction
Ikuti panduan dibawah ini untuk menggunakan komponen

## Daftar Isi
[Button](#button)

[Input](#input)

<h2 id="button">Button</h2>

Langkah:
### 1. Import komponen button dari direktori `components/UI/`
```
import Button from "../components/UI/Button"
```
### 2. Props
* `children: ReactNode`: Adalah children dari komponen button, misal: teks untuk button tersebut. Letakkan diatara opening dan closing tag.
* `className: string`: Digunakan untuk menambahkan class tambahan untuk elemen tersebut. Misal untuk mengatur width dari button. Bersifat opsional, nilai default adalah string kosong.

* `icon: reactElement`: Digunakan untuk memasukkan icon custom untuk button tersebut. Misal untuk menambahkan icon hati dalam button. Bersifat opsional, nilai default adalah null.
* `iconPosition: "left" | "right"`: Digunakan untuk mengatur posisi dari icon. Misal icon diletakkan di kiri atau kanan. Bersifat opsional, nilai default adalah "right".
* `onClick: () => {}`: Digunakan untuk menjalankan fungsi ketika button di click. Misal ketika di click akan mengubah suatu state.
* `color: "primary" | "danger" | "success" | "warning"| "white"`: Digunakan untuk mengubah warna dari button. Misal button akan diberi warna primary maka akan berubah menjadi ungu. Bersifat opsional, nilai default adalah "primary".
* `outline: boolean`: Digunakan untuk mengubah jenis dari button, apakah akan menggunakan background color atau outline saja. Bersifat opsional, nilai default adalah false.]
* `disabled: boolean`: Digunakan untuk mengganti state dari button menjadi disabled sehingga tidak dapat di-click, nilai default adalah false.
* `size: "sm" | "md" | "lg"`: Digunakan untuk mengubah ukuran dari button (padding). Bersifat opsional, nilai default adalah "lg".

### 3. Contoh
```
<Button 
   className="w-full" 
   icon={<HeartIcon />} 
   iconPosition="left" 
   onClick={handleClick}
   color="primary"
   outline={false}
   disabled={false}
   size="sm"
>
   Ini adalah children
</Button>
```

<h2 id="input">Input</h2>

Langkah:
### 1. Import komponen input dari direktori `components/UI/`
```
import Input from "../components/UI/Input"
```

### 2. Props
* `name: string`: Digunakan untuk memberi nama elemen input agar tidak terjadi ambigu atau konflik. 
* `label: string`: Digunakan untuk memberi label pada elemen input, posisi label berada pada bagian kiri atas elemen input.
* `type: "password" | "text" | "email" | "number"` : Digunakan untuk menentukan tipe dari elemen input. Khusus untuk password, akan menambahkan button untuk melihat password yang sedang diketikkan.
* `value: number | string`: Digunakan untuk menyimpan value dari elemen input. 
* `onChange: () => {}`: Digunakan untuk memasukkan fungsi onChange pada elemen input, misal agar pengguna dapat mengetikkan input.
* `placeholder: string`: Digunakan untuk memasukkan placeholder pada elemen input. Nilai default adalah string kosong,
* `isError: boolean`: Digunakan untuk menentukan apakah elemen input mengalami error, misal ketika pengguna salah memasukkan password, maka isError akan ditetapkan menjadi true dan input akan menjadi merah.
* `className: string`: Digunakan untuk menambahkan class tambahan untuk elemen tersebut. Misal untuk mengatur width dari button. Bersifat opsional, nilai default adalah string kosong

### 3. Contoh

```
<Input
   type="password"
   label="Password"
   name="password"
   className="w-1/3"
   placeholder="Password"
   isError={false}
   onChange={() => setInputValue(e.target.value)}
   value={inputValue}
/>
```