<div mpangilio="center">
  <p>
    <a href="https://lugha-swa.github.io">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lugha-swa/.github/main/rasilimali/mabango/swa-giza.png">
        <img width="100%" src="https://raw.githubusercontent.com/lugha-swa/.github/main/rasilimali/mabango/swa-mwanga.png" alt="Swa -- lugha ya kupanga ya Kiswahili inayojikusanya yenyewe">
      </picture>
    </a>
  </p>

[Tovuti](https://lugha-swa.github.io) | [Jifunze](https://lugha-swa.github.io/jifunze.html) | [Marejeo](https://lugha-swa.github.io/marejeo.html) | [Sakinisha](https://lugha-swa.github.io/sakinisha.html) | [Habari](https://lugha-swa.github.io/habari.html) | [Jamii](https://lugha-swa.github.io/jamii.html)

<br>

<a href="https://github.com/lugha-swa/swa/actions/workflows/ci.yml"><img src="https://github.com/lugha-swa/swa/actions/workflows/ci.yml/badge.svg" alt="Majaribio"></a>
<a href="https://github.com/lugha-swa/swa/releases/latest"><img src="https://img.shields.io/github/v/release/lugha-swa/swa?label=toleo&color=A34E14" alt="Toleo"></a>
<a href="#leseni"><img src="https://img.shields.io/badge/leseni-MIT%20%2F%20Apache--2.0-6B5E4A" alt="Leseni"></a>
<a href="https://github.com/lugha-swa/swa/discussions"><img src="https://img.shields.io/github/discussions/lugha-swa/swa?label=majadiliano&color=6B5E4A" alt="Majadiliano"></a>

</div>
<br>

**Swa** ni lugha ya kupanga ya mifumo yenye sintaksia kamili ya Kiswahili. Mkusanyaji wake umeandikwa kwa Swa yenyewe na hutoa ELF ya x86-64 moja kwa moja -- bila LLVM, bila kusanyiko, bila kiunganishi, bila libc. Mfululizo mzima wa kujikusanya huanzia **baiti 393 za mkono** na hujifunga hadi `kamili2 == kamili3`, sawa kwa baiti.

Swa hiyo hiyo inakusanya pia kwenda **WebAssembly** (kivinjari) na kwenda **ring 0** ([Kawira](https://github.com/lugha-swa/kawira), kiini kilichoandikwa kwa Swa).

## Nyaraka

Mwongozo kamili wa lugha uko kwenye [lugha-swa.github.io](https://lugha-swa.github.io). Hapa chini ni mwanzo wa haraka.

<details open>
<summary><b>Sakinisha</b></summary>
<br>

Toleo lililojengwa tayari (Linux x86-64) liko kwenye [matoleo](https://github.com/lugha-swa/swa/releases/latest): fungua tarball popote, `bin/swa` hupata `msingi/maktaba/` iliyo kando yake. Au kwa Docker:

```sh
docker run --rm -v "$PWD:/kazi" ghcr.io/lugha-swa/swa --programu p.swa > p
```

Kujenga kutoka chanzo, mahitaji ni Linux ya x86-64 pekee -- hakuna gcc, ld, nasm, libc wala bash:

```sh
git clone https://github.com/lugha-swa/swa && cd swa
./msingi/mjenzi.bin gharama/jenga.mapishi   # baiti 393 -> kusanyiko -> awali -> kamili -> bin/swa
```

Kwa anayetaka kuthibitisha chanzo bila kuamini `msingi/mjenzi.bin`: `./msingi/kizinduzi.bin gharama/mwanzo.kizinduzi` hujenga mjenzi kutoka chanzo chake kwa binari mbili za mwanzo pekee (`kwanza.bin` na `kizinduzi.bin`), kisha hulinganisha kila binari iliyogandishwa ([hati/mfululizo-huru.md](hati/mfululizo-huru.md)).

`jenga.mapishi` huanzia `msingi/kwanza.bin` (baiti 393 zilizoandikwa kwa mkono): kila hatua ya mfululizo huru hujengwa na iliyo chini yake, kisha `awali`, kisha `kamili`, kisha `kamili` hujijenga yenyewe kuwa `bin/swa`. `mjenzi` (kiendeshaji cha mapishi, `msingi/mfululizo/mjenzi.swm`) yenyewe ni programu ya lugha ya mashine ya Swa iliyojengwa kwa mfululizo huo huo; mapishi huthibitisha kwamba `msingi/mjenzi.bin` ni sawa kwa baiti na inayojengwa kutoka chanzo chake.

</details>

<details open>
<summary><b>Tumia</b></summary>
<br>

[`mifano/salamu.swa`](mifano/salamu.swa):

```swa
husisha { msingi/maktaba/kumbukumbu.swa }

muundo Nukta {
    n32 x;
    n32 y;
};

n32 umbali_mraba(Nukta* a, Nukta* b) {
    n32 dx = a->x - b->x;
    n32 dy = a->y - b->y;
    rudisha dx * dx + dy * dy;
}

n32 anza() {
    Nukta* a = tenga(ukubwa(Nukta));
    Nukta* b = tenga(ukubwa(Nukta));
    a->x = 1;  a->y = 2;
    b->x = 4;  b->y = 6;

    andika("Habari, %s!\n", "Dunia");
    andika("umbali^2 = %d\n", umbali_mraba(a, b));

    n32 i = 0;
    wakati (i < 3) {
        kama (i % 2 == 0) { andika("%d ni shufwa\n", i); }
        sivyo             { andika("%d ni witiri\n", i); }
        i = i + 1;
    }
    rudisha 0;
}
```

```sh
bin/swa --programu mifano/salamu.swa > salamu && chmod +x salamu && ./salamu
```

```
Habari, Dunia!
umbali^2 = 25
0 ni shufwa
1 ni witiri
2 ni shufwa
```

Mfano huu hukusanywa na kuendeshwa kwenye CI kila PR (`gharama/jaribu-mifano.mapishi`) -- msimbo ulio hapa juu hauwezi kupitwa na wakati kimya.

Chini ya Swa yenyewe kuna lugha ya mashine ya Swa ([`hati/kusanyiko-x86.md`](hati/kusanyiko-x86.md)). Mfano wake: [`mifano/mkusanyaji_mdogo.swm`](mifano/mkusanyaji_mdogo.swm), mkusanyaji mdogo kamili (vigeu vya `n32`, `rudisha` ya `+ - *`) -- `./jengo/kusanyiko < mifano/mkusanyaji_mdogo.swm > m` baada ya `jenga.mapishi`, kisha `./m 'n32 anza() { rudisha 42; }' > p`.

</details>

<details>
<summary><b>Malengo mengine</b></summary>
<br>

| Lengo | Amri | Matokeo |
|---|---|---|
| Linux x86-64 | `bin/swa --programu p.swa > p` | ELF inayojitegemea |
| WebAssembly | `bin/swa --wasm p.swa > p.wasm` | moduli ya `.wasm` kwa kivinjari; `bin/swa --wasm-js > swa-js.js` huandika kiolesura cha jumla, na DOM na matukio ni Swa ([`msingi/maktaba/kivinjari.swa`](msingi/maktaba/kivinjari.swa); mfano: [`mifano/kivinjari/`](mifano/kivinjari/)) |
| Linux ARM64 | `bin/swa --arm64 p.swa > p` | ELF tuli ya AArch64 kutoka [IR ya mstari](hati/ir.md); vipande vimepangwa kwa KB 64 kwa ajili ya simu zenye kurasa za KB 16 au 64 |
| Android | `bin/swa --android p.swa > p` / `bin/swa --arm64-maktaba p.swa > libp.so` | PIE ya Android (kazi za `nje` kupitia `/system/bin/linker64`), au maktaba ya pamoja inayosafirisha `anza` kwa NativeActivity |
| Ring 0 | `bin/swa --kiini p.swa > p.bin` | msimbo bapa kwa [Kawira](https://github.com/lugha-swa/kawira) (kazi ya kwanza lazima iwe `anza`) |
| IR | `bin/swa --tafsiri p.swa` / `bin/swa --kati p.swa` | tekeleza au chapisha [IR ya mstari](hati/ir.md) -- msingi wa RISC-V 64, ARM64 na Mizani |

</details>

## Lugha kwa ufupi

| Kipengele | Maelezo |
|---|---|
| **Maneno muhimu 13** | `muundo` `rudisha` `kama` `sivyo` `wakati` `kwa` `fanya` `acha` `endelea` `chagua` `hali` `husisha` `achilia` -- mengine yote ni maktaba |
| **Aina** | familia tano: `n` (nambari), `a` (bila ishara), `d` (desimali), `b` (mifumo ya biti), `w` (tupu) -- upana 8/16/32/64, mf. `n32`, `d64`, `b8`, `w0`; pia `b1` (biti moja) |
| **Biti** | familia `b` ni bendera na maski: `& \| ^ ~ << >> == !=` pekee -- hesabu na mpangilio (`+ - * / %`, `< >`) hazina maana kwa biti na zinakataliwa kwa sauti |
| **Kumbukumbu** | `tenga` / `achilia` / `badili` -- moja kwa moja, bila ukusanyaji taka |
| **Moduli** | `husisha { njia/ya/faili.swa }` -- hutatuliwa na mkusanyaji; mzunguko hukataliwa kwa sauti |
| **Kanuni** | programu hukusanywa sahihi **au** hukataliwa kwa sauti. Jibu baya la kimya ni hitilafu |

## Hali ya mradi

| Kipimo | Hali |
|---|---|
| Mfululizo wa majaribio (awali + kamili, uthabiti) | [yote yanapita](https://github.com/lugha-swa/swa/actions/workflows/ci.yml) |
| Mkimbiaji wa majaribio wa Swa asili (bila bash) | [yote yanapita](https://github.com/lugha-swa/swa/actions/workflows/ci.yml) |
| WebAssembly | [yote yanapita](https://github.com/lugha-swa/swa/actions/workflows/ci.yml) |
| `--kiini` (ring 0) | [yote yanapita](https://github.com/lugha-swa/swa/actions/workflows/ci.yml) |
| IR (mtafsiri dhidi ya msimbo wa mashine) | programu 161 sawa kabisa ([hati/ir.md](hati/ir.md)) |
| Kujikusanya | `kamili2 == kamili3`, sawa kwa baiti |
| Awali (chanzo cha uaminifu) | hujengwa na kujaribiwa kabla ya kila kugandishwa |

Mipaka inayojulikana imeandikwa wazi kwenye [hati/mipaka.md](hati/mipaka.md); ramani iko kwenye [hati/ramani.md](hati/ramani.md).

## Muundo wa hazina

| Njia | Maelezo |
|---|---|
| [`msingi/kwanza.bin`](msingi) | baiti 393 za mkono -- mwanzo wa mfululizo |
| [`msingi/kizinduzi.bin`](msingi) | baiti 839 za mkono -- awali ya pili: huendesha hatua za mwanzo hadi mjenzi ujengwe kutoka chanzo chake ([`kizinduzi.maoni`](msingi/kizinduzi.maoni)) |
| [`msingi/awali.swm`](msingi) | awali -- mkusanyaji mdogo uliogandishwa, kwa lugha ya mashine ya Swa; hujengwa na mfululizo huru |
| [`msingi/mkusanyaji/`](msingi/mkusanyaji) | msomaji, mchanganuzi, mkaguzi, uzalishaji (x86-64 na WASM) |
| [`msingi/maktaba/`](msingi/maktaba) | kumbukumbu, mfuatano, orodha, ramani, faili, hesabu, takwimu, ... |
| [`majaribio/`](majaribio) | majaribio ya programu, WASM na kiini |
| [`gharama/`](gharama) | ujenzi na wakimbiaji wa majaribio |
| [`hati/`](hati) | uthibitisho wa lugha, mipaka, ramani |

## Ikolojia

| Hazina | Maelezo |
|---|---|
| [lugha-swa/swa](https://github.com/lugha-swa/swa) | mkusanyaji na maktaba ya msingi -- hazina hii |
| [lugha-swa/kawira](https://github.com/lugha-swa/kawira) | Swa kwenye ring 0 -- kiini kinachoanzisha, iliyoandikwa kwa Swa |
| [lugha-swa/uchapaji-swa](https://github.com/lugha-swa/uchapaji-swa) | msomaji wa TrueType na kijazaji cha glyph, bila FreeType |
| [lugha-swa/tree-sitter-swa](https://github.com/lugha-swa/tree-sitter-swa) | sarufi ya Tree-sitter -- rangi za sintaksia kwenye vihariri |
| [lugha-swa.github.io](https://github.com/lugha-swa/lugha-swa.github.io) | tovuti na mwongozo wa lugha |

## Changia

Michango inakaribishwa -- kila kitu kwenye mradi (msimbo, maoni, mabadiliko, PR) kiko kwa Kiswahili. Soma [CONTRIBUTING.md](CONTRIBUTING.md), kisha angalia [masuala ya waanzishaji](https://github.com/lugha-swa/swa/labels/good-first-issue). Mabadiliko yote huingia kupitia PR; `main` inalindwa na CI lazima iwe kijani.

Ripoti hitilafu kwenye [Issues](https://github.com/lugha-swa/swa/issues), uliza swali kwenye [Discussions](https://github.com/lugha-swa/swa/discussions). Masuala ya usalama: [SECURITY.md](SECURITY.md).

## Leseni

Kwa chaguo lako, [Apache 2.0](LICENSE-APACHE) au [MIT](LICENSE-MIT).

<br>
<div mpangilio="center">
  <a href="https://github.com/lugha-swa"><img src="https://raw.githubusercontent.com/lugha-swa/.github/main/rasilimali/nembo/nembo-64.png" width="28" alt="lugha-swa"></a>
  <br>
  <sub>lugha-swa - Afrika ya Mashariki</sub>
</div>
