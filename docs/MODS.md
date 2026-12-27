# Making mods

*[Bahasa Indonesia ada di bawah](#cara-bikin-mod)*

Open the Recomp settings in the main menu, then the row Mods. The same guide is there under *How to make a mod*, where each prompt has a button that
copies it.

## What is a mod?

A mod changes how a character looks. There are two kinds: new PICTURES (colours of the clothes, face, hair) and a new 3D SHAPE (a different body). First time? Start with the pictures, that is the easiest.

## A. New pictures

1. Press the Models tab at the top. Pick the character on the left.

2. Press Export, then Pictures, then save. You get one zip file.

3. Open the zip in your Files app and extract it. Inside are pictures. They look flat and odd, like clothes cut open and laid out. That is how they should be.

4. Open an AI that can edit pictures, for example ChatGPT or Gemini. Send it ONE picture from the zip.

5. Press the button below. In the AI, hold your finger on the text box and choose Paste. Replace [YOUR IDEA] with what you want, for example: a black jacket with gold lines. Send it.

```text
The picture I sent is the flat texture (UV map) of a 3D game character. Please edit this exact picture.

What I want: [YOUR IDEA]

Rules you must follow:
1. Keep the layout exactly the same. Every piece, eye, mouth, seam and edge stays in the same place, with the same size and direction.
2. Only change colours, patterns, materials and small details inside each piece.
3. Give back one picture with the same width-to-height ratio and the same framing. Do not crop, zoom, rotate or add a border.
4. Fill the whole picture. No new background, no text, no watermark.
5. Do not draw a person, a 3D view or a mannequin. The result must stay a flat texture.
6. Flat, even light: no strong shadows or highlights.
```

6. Save the AI's picture to your phone.

7. Come back here. Open the same character in the Models tab, press Import and pick that picture.

8. If you are asked which part the picture is for, look at the guess. Right? Press Yes, put it there. Wrong? Press No.

9. Done! Turn the model to see it. The game has changed too.

## A new face

The same steps, but send THREE pictures to the AI: the face picture from the zip, contoh_3d.png from the zip, and a picture of the face you want. Then use this prompt. Photos of real people only if they agree.

```text
I sent three pictures. Picture 1 is the flat face texture (UV map) of a 3D game character. Picture 2 shows how that texture looks on the 3D model. Picture 3 is the face I want.

Repaint picture 1 so that the character gets the face of picture 3.

Rules you must follow:
1. The result is picture 1 with new paint, NOT a portrait. Keep it flat and stretched as it is.
2. Eyes, eyebrows, nose, mouth, ears and hairline stay at exactly the same position and size as in picture 1.
3. Take only skin tone, eye colour, eyebrows, lips, beard, make-up and marks from picture 3.
4. Same width-to-height ratio and framing. Do not crop, zoom or rotate. Fill the whole picture, no text.
5. Match the drawing style of picture 1, with flat, even light.
```

## The AI's picture has moved or is a mess?

If eyes or seams are in another place, send the original picture again and paste this prompt.

```text
Your last result does not fit: parts have moved. I am sending the original texture again.

Start over from this original picture. Put your new version exactly on top of it: every eye, mouth, seam and edge at the same pixel position and the same size as in the original. Change only the paint inside the shapes. Same width-to-height ratio, no cropping, no border, no text. Before you answer, compare your picture with the original and correct everything that has moved.
```

## B. A new 3D shape with an AI

You need not know 3D. The AI makes the body, the game puts the bones in by itself.

1. Open an AI website that makes 3D models, for example Meshy or Tripo.

2. Copy this prompt, paste it there and replace [YOUR CHARACTER] with what you want.

```text
[YOUR CHARACTER], full body, one single character, standing upright in a T-pose: arms straight out to the sides, palms down, fingers slightly apart, legs a little apart, looking straight ahead, neutral face. Anime game style. Realistic human proportions, about 7 heads tall. Clothes and hair close to the body, no long loose cape. Empty hands, no weapon, no base, no floor, nothing else in the scene. Clean low-poly game mesh, about 20,000 triangles, one coloured texture.
```

3. Download the result as GLB. If you can choose the number of polygons or triangles, take about 20 thousand. 150 thousand is the most.

4. Here, open the character you want to replace in the Models tab. Press Import and pick the GLB. Done!

Fingers and faces may move a little stiffly. That is normal.

## C. A new 3D shape with Blender (on a PC)

1. In the Models tab pick the character, press Export, then 3D model. Send that GLB file to your PC.

2. In Blender press File, Import, glTF 2.0 and pick the file.

3. Change what you like. Every piece has a name: atas1 is the jacket, bawah1 the trousers, kaki1 and kaki2 the boots. Deleted in Blender = gone in the game. Add a hat and it moves along.

4. Do NOT rename the objects that were there. Do NOT move the bones. Leave the arms stretched out.

5. Press File, Export, glTF 2.0. Choose the format GLB and turn Compression off.

6. Send the GLB to your phone, press Import here and pick it. Done!

Never used Blender? Copy this prompt into ChatGPT, Claude or Gemini. It will lead you one step at a time.

```text
Help me change a 3D game character in Blender. I am a complete beginner, so talk to me in very simple words, in English. Give me ONE step at a time, say exactly which menu or key to press, and wait until I write "done".

The file: a GLB of the character, exported from a game. It has a skeleton (armature), several mesh objects and their textures.

What I want to change: [YOUR IDEA]

Rules, or the game will not take it:
1. Import with File > Import > glTF 2.0.
2. Do not rename the objects that are already there. For example atas1 is the jacket, bawah1 the trousers, kaki1 and kaki2 the boots.
3. Do not move, rename or delete bones. Do not change the pose: the arms stay stretched out. Do not move, turn or scale the whole character.
4. I may delete objects, change their shape and add new objects. New objects need no bone weights.
5. There is no body under the clothes. If I delete clothes, help me fill the hole.
6. The whole model stays under 150,000 triangles.
7. At the end: File > Export > glTF 2.0, format glTF Binary (.glb), Compression off.

Start with the first step now.
```

## Blades, scabbards, ODM gear and horses

The same as part C. If you make a new sword, put it exactly where the old one is: its handle on the old handle, pointing the same way. Delete the old sword, then Export.

The new shape is only for the weapon you opened. Other swords with the same original shape do not change.

## If something goes wrong

The picture is not recognised: pick the part on the right first, then press Replace picture.

You want the old look back: pick the part and press Restore original. Or switch the mod off under My mods.

The uniform changed on one person only: pick the part, then press For everyone.

You deleted the jacket and there is a hole: there is no body under the clothes. Make a T-shirt or arms to fill it.

Pictures may be larger, up to 2x the original. The shape must stay the same: square stays square.

## Send it to a friend

Under My mods press the pencil to give it a name, then the arrow to save it as a zip. Send that zip. Your friend only presses Import.

Mods never touch your save.

---

# Cara bikin mod

Buka Pengaturan Recomp di main menu, lalu baris Mod. Panduan yang sama ada di tab *Cara bikin mod*, dan tiap prompt di sana punya tombol salin.

## Mod itu apa?

Mod mengganti tampilan karakter. Ada dua jenis: ganti GAMBAR (warna baju, wajah, rambut) dan ganti BENTUK 3D (badannya jadi lain). Baru pertama kali? Mulai dari ganti gambar, itu yang paling gampang.

## A. Ganti gambar

1. Tekan tab Model di atas. Pilih karakternya di sebelah kiri.

2. Tekan Ekspor, lalu pilih Gambar, lalu simpan. Kamu dapat satu file zip.

3. Buka zip itu di aplikasi File, lalu ekstrak. Isinya gambar-gambar. Kelihatannya gepeng dan aneh, seperti baju yang digunting lalu dibentangkan. Itu memang benar begitu.

4. Buka AI yang bisa mengedit gambar, misalnya ChatGPT atau Gemini. Kirim SATU gambar dari zip tadi ke AI itu.

5. Tekan tombol di bawah ini. Lalu di AI, tahan jari di kotak tulisan dan pilih Tempel. Ganti [IDE KAMU] dengan maumu, misalnya: jaket hitam dengan garis emas. Kirim.

```text
The picture I sent is the flat texture (UV map) of a 3D game character. Please edit this exact picture.

What I want: [IDE KAMU]

Rules you must follow:
1. Keep the layout exactly the same. Every piece, eye, mouth, seam and edge stays in the same place, with the same size and direction.
2. Only change colours, patterns, materials and small details inside each piece.
3. Give back one picture with the same width-to-height ratio and the same framing. Do not crop, zoom, rotate or add a border.
4. Fill the whole picture. No new background, no text, no watermark.
5. Do not draw a person, a 3D view or a mannequin. The result must stay a flat texture.
6. Flat, even light: no strong shadows or highlights.
```

6. Simpan gambar buatan AI ke HP.

7. Kembali ke sini. Buka karakter yang sama di tab Model, tekan Impor, lalu pilih gambar tadi.

8. Kalau muncul pertanyaan gambar ini untuk bagian mana, lihat tebakannya. Benar? Tekan Ya, pasang. Salah? Tekan Bukan.

9. Selesai! Putar modelnya untuk melihat hasilnya. Di dalam game juga langsung berubah.

## Khusus ganti wajah

Langkahnya sama, tapi kirim TIGA gambar ke AI: gambar wajah dari zip, contoh_3d.png dari zip, dan gambar wajah yang kamu mau. Lalu pakai prompt ini. Foto orang asli hanya boleh kalau orangnya setuju.

```text
I sent three pictures. Picture 1 is the flat face texture (UV map) of a 3D game character. Picture 2 shows how that texture looks on the 3D model. Picture 3 is the face I want.

Repaint picture 1 so that the character gets the face of picture 3.

Rules you must follow:
1. The result is picture 1 with new paint, NOT a portrait. Keep it flat and stretched as it is.
2. Eyes, eyebrows, nose, mouth, ears and hairline stay at exactly the same position and size as in picture 1.
3. Take only skin tone, eye colour, eyebrows, lips, beard, make-up and marks from picture 3.
4. Same width-to-height ratio and framing. Do not crop, zoom or rotate. Fill the whole picture, no text.
5. Match the drawing style of picture 1, with flat, even light.
```

## Hasil AI bergeser atau berantakan?

Kalau mata atau jahitannya pindah tempat, kirim lagi gambar aslinya ke AI, lalu tempel prompt ini.

```text
Your last result does not fit: parts have moved. I am sending the original texture again.

Start over from this original picture. Put your new version exactly on top of it: every eye, mouth, seam and edge at the same pixel position and the same size as in the original. Change only the paint inside the shapes. Same width-to-height ratio, no cropping, no border, no text. Before you answer, compare your picture with the original and correct everything that has moved.
```

## B. Ganti bentuk 3D pakai AI

Tidak perlu bisa 3D. Badannya dibuat AI, tulangnya dipasangkan otomatis oleh game.

1. Buka web AI pembuat model 3D, misalnya Meshy atau Tripo.

2. Salin prompt ini, tempel di sana, lalu ganti [KARAKTER KAMU] dengan maumu.

```text
[KARAKTER KAMU], full body, one single character, standing upright in a T-pose: arms straight out to the sides, palms down, fingers slightly apart, legs a little apart, looking straight ahead, neutral face. Anime game style. Realistic human proportions, about 7 heads tall. Clothes and hair close to the body, no long loose cape. Empty hands, no weapon, no base, no floor, nothing else in the scene. Clean low-poly game mesh, about 20,000 triangles, one coloured texture.
```

3. Unduh hasilnya dengan format GLB. Kalau bisa memilih jumlah poligon atau segitiga, pilih sekitar 20 ribu. Paling banyak 150 ribu.

4. Di sini, buka karakter yang mau diganti di tab Model. Tekan Impor, lalu pilih file GLB tadi. Selesai!

Wajar kalau jari dan wajahnya bergerak agak kaku.

## C. Ganti bentuk 3D pakai Blender (di PC)

1. Di tab Model, pilih karakternya, tekan Ekspor, lalu Model 3D. Kirim file GLB itu ke PC.

2. Di Blender tekan File, Import, glTF 2.0, lalu pilih filenya.

3. Ubah sesukamu. Tiap potongan punya nama: atas1 itu jaket, bawah1 celana, kaki1 dan kaki2 sepatu. Dihapus di Blender = hilang di game. Ditambah topi = topinya ikut bergerak.

4. JANGAN ganti nama benda yang sudah ada. JANGAN geser tulangnya. Biarkan tangannya terentang.

5. Tekan File, Export, glTF 2.0. Pilih format GLB dan matikan Compression.

6. Kirim file GLB itu ke HP, tekan Impor di sini, pilih filenya. Selesai!

Belum pernah pakai Blender? Salin prompt ini ke ChatGPT, Claude, atau Gemini. Nanti kamu dituntun satu langkah demi satu langkah.

```text
Help me change a 3D game character in Blender. I am a complete beginner, so talk to me in very simple words, in Indonesian (Bahasa Indonesia). Give me ONE step at a time, say exactly which menu or key to press, and wait until I write "done".

The file: a GLB of the character, exported from a game. It has a skeleton (armature), several mesh objects and their textures.

What I want to change: [IDE KAMU]

Rules, or the game will not take it:
1. Import with File > Import > glTF 2.0.
2. Do not rename the objects that are already there. For example atas1 is the jacket, bawah1 the trousers, kaki1 and kaki2 the boots.
3. Do not move, rename or delete bones. Do not change the pose: the arms stay stretched out. Do not move, turn or scale the whole character.
4. I may delete objects, change their shape and add new objects. New objects need no bone weights.
5. There is no body under the clothes. If I delete clothes, help me fill the hole.
6. The whole model stays under 150,000 triangles.
7. At the end: File > Export > glTF 2.0, format glTF Binary (.glb), Compression off.

Start with the first step now.
```

## Bilah, sarung, ODM Gear, dan kuda

Caranya sama dengan bagian C. Kalau membuat pedang baru, taruh persis di tempat pedang lama: pegangannya di pegangan lama, arahnya sama. Hapus pedang lamanya, lalu Export.

Bentuk baru hanya untuk senjata yang kamu buka. Pedang lain yang bentuk aslinya sama tidak ikut berubah.

## Kalau ada masalah

Gambarnya tidak dikenali: pilih dulu bagiannya di sebelah kanan, lalu tekan Ganti gambar.

Mau seperti semula: pilih bagiannya, tekan Kembalikan asli. Atau matikan modnya di tab Mod saya.

Seragamnya cuma berubah di satu orang: pilih bagiannya, lalu tekan Untuk semua.

Jaket dihapus lalu badannya bolong: memang tidak ada badan di balik baju. Buatkan kaos atau lengan untuk mengisinya.

Gambar boleh lebih besar, paling besar 2x aslinya. Bentuknya harus sama: kotak tetap kotak.

## Kirim ke teman

Di tab Mod saya, tekan pensil untuk memberi nama, lalu tekan panah untuk menyimpannya jadi zip. Kirim zip itu. Temanmu tinggal tekan Impor.

Tenang saja, mod tidak pernah menyentuh save kamu.
