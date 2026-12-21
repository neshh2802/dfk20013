# Info JTMK — pelan laman web

- Nama:
- No. pendaftaran:
- Tema: Info JTMK (Jabatan Teknologi Maklumat & Komunikasi, Politeknik Balik Pulau)

## Halaman

| Fail | Halaman | Tujuan |
|---|---|---|
| index.html | Utama | Pengenalan jabatan dan aktiviti |
| akademik.html | Akademik | Program, trek pengajian, kerjaya graduan dan kira purata markah |
| galeri.html | Galeri | Gambar makmal dan aktiviti jabatan, muat turun gambar |
| daftar.html | Daftar Minat | Borang minat dengan semakan |
| tentang.html | Tentang Kami | Siapa kami, unit, lokasi dan hubungi |

## LA2B — CSS implementation

- External CSS: `css/style.css`, linked on all five HTML pages.
- Internal CSS: `.hasil-besar` in `akademik.html`.
- Inline CSS: `style="border: 0;"` on the map iframe in `tentang.html`.
- Seven selector types: element, group, class, ID, descendant, pseudo-class and attribute.

### Specificity experiment answers

1. `.hero h1` wins over `h1` because a class selector has higher specificity.
2. `#ujian` wins because an ID selector has higher specificity than a class selector.
3. `style="color: pink;"` wins over the normal ID rule because inline styles have higher specificity.
4. Moving the `h1` rule to the bottom does not override the higher-specificity inline style.

The temporary specificity rules and `id="ujian"` / pink inline style should not remain in the submitted pages.
