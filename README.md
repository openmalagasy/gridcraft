**Teny malagasy** · [English](README-en.md)

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>

<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.gridcraft.png" width="128" height="128" alt="Kisarin’ny GridCraft: takelaka eo ambony efamira maitso">
</p>

<h1 align="center">GridCraft</h1>

<p align="center">
  <b>Takelaka kajy sy angona: rindrankajy maoderina, haingana, misokatra ny loharanony ary nosoratana manontolo tamin’ny Rust.</b>
</p>

<p align="center">
  Rindrankajy takelaka haingana sy misokatra loharano, novolavolaina tsy naka kaody tamin’ny vokatra hafa.
  Mandeha mivantana amin’ny macOS, Windows, Linux ary BSD izy, sady mandeha amin’ny mpitety tranonkala amin’ny alalan’ny WebAssembly.<br>
  <i>Avy amin’ny ekipan’ny ArtCraft.</i>
</p>

<p align="center">
  <img alt="Nosoratana tamin’ny Rust" src="https://img.shields.io/badge/nosoratana%20tamin%27ny-Rust-147a40?style=flat-square&logo=rust&logoColor=white">
  <img alt="Mandeha amin’ny macOS, Windows, Linux, BSD ary tranonkala" src="https://img.shields.io/badge/mandeha%20amin%27ny-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20BSD%20%C2%B7%20Web-1f9d55?style=flat-square">
  <img alt="Fahazoan-dalana: MIT na Apache-2.0" src="https://img.shields.io/badge/fahazoan--dalana-MIT%20%2F%20Apache--2.0-147a40?style=flat-square">
  <img alt="Azo fehezin’ny mpiasa mandeha ho azy amin’ny MCP" src="https://img.shields.io/badge/mpiasa%20mandeha%20ho%20azy-MCP-1f9d55?style=flat-square">
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_gridcraft"><img alt="Nohamarinin’i SonarCloud" src="https://img.shields.io/badge/Nohamarinin%27i-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin’i CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/gridcraft?style=flat-square&label=Nodinihin%27i%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin’ny vondrom-piarahamonina ArtCraft ao amin’ny Discord" src="https://img.shields.io/badge/Midira%20ao%20amin%27ny%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/gridcraft"><b>GridCraft ao amin’ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ny Crafting Apps rehetra</a>
</p>

<br>

<p align="center">
  <img src="docs/images/hero-sales.png" alt="Mampiseho tabilao fanaraha-maso ny varotra isan-telovolana ny GridCraft: misy andalana mifandimby loko, bokotra sivana, andalana fitambarany, bara maneho angona, zana-tsipìka sy kisary kely anaty sela, ary eo akaikiny ny kisary misy tsanganana mivondrona sy ny kisary boribory" width="100%">
  <br><sub><b>Tabilao fanaraha-maso ny varotra isan-telovolana</b>: tabilao misy fitambarany, fandrafetana misy fepetra, kisary kely anaty sela ary kisary roa miova miaraka amin’ny angona. Namboarina tamin’ny baiko GridCraft avokoa (<code>Rakitra → Vaovao → Santionany</code>).</sub>
</p>

> [!NOTE]
> **Vondrom-piarahamonin’ny mpanakanto avy amin’ny sehatra rehetra ny ArtCraft.** Ao ny
> mpanao hosodoko, mpaka sary, mpanao sarimihetsika, mpanao kisary, mpamolavola, mpanao
> sarimiaina, mpankafy ary izay vao nandray pensilihazo tamin’ny herinandro lasa. Raha
> mamorona ianao, dia anisantsika. **[Miarahabà anay ao amin’ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#topi-maso">Topi-maso</a> ·
  <a href="#nahoana-no-gridcraft">Nahoana no GridCraft?</a> ·
  <a href="#fanombohana-haingana">Fanombohana haingana</a> ·
  <a href="#ho-anny-mpiasa-mandeha-ho-azy">Ho an’ny mpiasa mandeha ho azy</a> ·
  <a href="#rafitra">Rafitra</a> ·
  <a href="#drafitra-fampandrosoana">Drafitra fampandrosoana</a> ·
  <a href="#fisintomana">Fisintomana</a> ·
  <a href="#ny-fianakaviana-crafting-apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="#fahazoan-dalana-sy-fankasitrahana">Fahazoan-dalana sy fankasitrahana</a>
</p>

## Topi-maso

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/budget.png" alt="Tetibolan’ny tokantrano misy endri-isa ho an’ny kaonty, fanasongadinana mena ny fandaniana nihoatra, ambaratongan-doko maitso–mavo–mena ho an’ny isan-jato lany, andalana fitambarany misy sisiny roa sosona ary kisary bara marindrano mampitaha ny tetibola sy ny tena fandaniana" width="100%"><p align="center"><sub><b>Fandrafetana.</b> Endri-isa ho an’ny kaonty, endriky ny sela, fitsipika misy fepetra, ambaratongan-doko, lohateny mijanona eo ary kisary bara.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/grades-formulas.png" alt="Tabilao naoty misy salan’isa sy naoty an-tsoratra kajiana amin’ny IFS, fanasongadinana maitso ny naoty A, bara maneho angona ary vakizoro Raikipohy misokatra eo amin’ny tahirin’ny fiasa" width="100%"><p align="center"><sub><b>Raikipohy.</b> Fiasa maherin’ny 500, matrisa miova habe, LET sy LAMBDA ary fanondroana voarafitra ao amin’ny tabilao.</sub></p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/dark-insert.png" alt="Tabilao fanaraha-maso ny varotra amin’ny endrika maizina, misokatra ny vakizoro Fampidirana: tabilao famintinana, tabilao, sary, endrika, kisary, kisary kely, rohy, fanehoan-kevitra, boaty misy soratra ary tandindona" width="100%"><p align="center"><sub><b>Endrika maizina</b> sy ny vakizoro Fampidirana: tabilao, kisary, kisary kely anaty sela, sary, endrika, rohy ary fanehoan-kevitra.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/pivot.png" alt="Tabilao famintinana ny vola miditra isam-paritra sy isam-bokatra, misy sivana araka ny fantsona, fitambarany sy endri-bola, ary tontonana mampiseho ny saha efa voafantina sy ireo faritra Sivana, Tsanganana, Andalana ary Sanda" width="100%"><p align="center"><sub><b>Tabilao famintinana.</b> Lisitry ny saha, sivana, fandaminana, fanakambanana daty sy fomba fampisehoana sanda, azo tehirizina sy vakina amin’ny XLSX.</sub></p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/format-chart.png" alt="Tabilao fanaraha-maso ny varotra, voafantina ny kisary misy tsanganana ka hita ny tahony fanovana habe sy ny sisin’ny angona loharano; misokatra ny vakizoro Volavolan’ny kisary sy ny tontonana Fandrafetana kisary" width="100%"><p align="center"><sub><b>Kisary.</b> Karazany 17, vakizoro Volavolan’ny kisary sy tontonana Fandrafetana. Ny fisafidianana kisary dia mampiseho ny faritry ny angona loharano.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/page-break.png" alt="Tetibolan’ny tokantrano ao amin’ny topi-mason’ny fisarahan-pejy: sisiny manga ny faritra hatonta, tsipika mitsitapitapy ny fisarahana, misy marika Pejy 1 sy Pejy 2 ary volondavenona ny faritra ivelany" width="100%"><p align="center"><sub><b>Topi-mason’ny fisarahan-pejy</b>, fikirakirana fanontana, fanondranana PDF ary fanontana.</sub></p></td>
</tr>
</table>

## Nahoana no GridCraft?

- **Mora zatra.** Ahitana ny bara misy vakizoro, bara raikipohy, boatin’anarana, vakizoron’ny
  takelaka, hitsin’ny fitendry, tahon’ny famenoana, fanondroana miloko rehefa misafidy sela
  ao anaty raikipohy, fandrafetana sela, fametahana manokana, fandrafetana misy fepetra,
  tabilao, kisary ary maro hafa.
- **Mifanaraka amin’ny rakitra efa ampiasainao.** XLSX no endrika fototra: voatahiry sy
  tafaverina ny endrika, lohahevitra, raikipohy (anisan’izany ny matrisa miova habe),
  tabilao, fandrafetana misy fepetra, fanamarinana, fanehoan-kevitra, rohy, kisary, sary,
  kisary kely anaty sela, tabilao famintinana ary fikirakirana fanontana. Manohana CSV sy
  TSV koa izy. Rehefa sokafana ny `.xls` 97–2003 dia azo ny sanda, raikipohy ary endri-isa;
  mbola tsy tafiditra ny fandrafetana sy ny singa hafa.
  [Azo ampidirina ny angona XLSB](docs/xlsb-import.md) sy
  [ODS](docs/ods-import.md), ka ny sanda voatahiry no alaina fa tsy ny raikipohy.
  [Azo ampidirina ao anaty sela ny sary raikitra](docs/cell-pictures.md);
  mifanaraka amin’ny haben’ny sela izy sady mihetsika miaraka amin’ny angona.
- **Mahavita asa maro.** Mampiasa sarin’ny fifampiankinana ny motera fikajiana, manohana
  matrisa miova habe sy vokatra miparitaka ho azy amin’ny sela manodidina, ary manana
  fiasa maherin’ny 500, anisan’izany LET, LAMBDA, MAP, REDUCE, SCAN, BYROW, BYCOL ary MAKEARRAY.
  Misy fanondroana voarafitra, kaody endri-isa maro, fandaharana, sivana mandeha ho azy,
  famenoana araka ny lamina, fanamarinana angona, fandaminana anaty vondrona ary fitambaran’ny ampahany.
- **Haingana.** Amin’ny fanovana ihany no adika ny ampahan’ny bokin’asa, ka kely ny
  vesatry ny tantaran’ny fanovana. Izay voakasiky ny fiovana ihany no kajiana indray,
  ary izay hita eo amin’ny efijery ihany no alamin’ny takelaka.
- **Azo fehezin’ny mpiasa mandeha ho azy.** Baiko avokoa ny bokotra, singan’ny menio,
  varavarankely fifampiresahana, tsindry amin’ny fitendry ary fihetsiky ny totozy.
  Azo alefa amin’ny fantsona JSON, mpizara **MCP** na rindran-baiko **CLI** izy ireo.
- **Azo ampiasaina amin’ny sehatra maro.** Kaody Rust iray ho an’ny solosaina sy ny tranonkala.
  Tsy misy famandrihana, mpizara fanamarinana fahazoan-dalana na fanangonana antontanisa momba ny fampiasana.

## Fanombohana haingana

```sh
cargo run --release -p gridcraft                              # rindrankajy ho an’ny solosaina
cargo run --release -p gridcraft -- --sample sales            # sokafy ny santionany (sales, budget, grades)
cargo run --release -p gridcraft -- book.xlsx                 # sokafy ny bokin’asa iray
cargo run --release -p gridcraft -- --sample sales --control 7979   # miaraka amin’ny fantsona JSON
cargo xtask ci                                                 # fmt, clippy, fitsapana, loharano, sosona, wasm
```

Safidio ny **Malagasy** ao amin’ny **File › Options › Interface language** na ao amin’ny
vakizoro **View**. Safidio kosa ny **Español** eo amin’ny **View → Interface language** raha
hampiasa [anaran’ny fiasa espaniola, faingo desimala ary teboka sy faingo hanasarahana tohana](docs/formula-input.md).
Ny bokin’asa, ny fifanakalozana amin’ny solaitra fanaovana dika ary ny API dia mbola mampiasa
ny rafitra fanoratana anglisy.

### Tranonkala

[Andramo amin’ny teny malagasy ny GridCraft](https://openmalagasy.github.io/gridcraft/?lang=mg&sample=sales)
miaraka amin’ny santionan’ny bokin’asa momba ny varotra.

```sh
cd apps/gridcraft-web && trunk build --release     # → dist/web (azo ampiantranoina amin’ny mpizara tranonkala tsotra)
cd apps/gridcraft-web && trunk serve --release     # http://127.0.0.1:8771  (?sample=sales dia manokatra santionany)
```

Ilaina ny [trunk](https://trunk-rs.github.io/trunk/) sy ny lasibatra `wasm32-unknown-unknown`.
Mampiasa ny mpifidy rakitry ny mpitety tranonkala ny **Sokafana** (azo tarihina ao koa ny rakitra);
misintona ny bokin’asa kosa ny **Tehirizina**.

### Hitsin’ny fitendry amin’ny bara misy vakizoro

Tsindrio dia avotsory ny **Alt ankavia** amin’ny Windows, Linux na BSD, na **F10** amin’ny
sehatra rehetra. Soraty tsirairay avy ny litera amin’ny iray amin’ireto filaharana manaraka
ireto. Miseho eo amin’ny bokotra sy ny singan’ny menio tohanan’ny vakizoro Fandraisana ny
marika. Amin’ny macOS, ampiasao ny F10 (na Fn+F10 raha takin’ny fitendry). Mbola azo
ampiasaina hanoratana tarehintsoratra misy tsindrim-peo ny Option.

| Filaharana aorian’ny Alt/F10 | Asa |
|---|---|
| `H A L` / `H A C` / `H A R` | Alahatra ankavia / afovoany / ankavanana |
| `H V S` na `E S` taloha | Sokafana ny Fametahana manokana |
| `H O I` na `O C A` taloha | Ampifanaraho ny sakan’ny tsanganana voafantina |

Ao amin’ny Fametahana manokana, ny **T/V/F/C** dia misafidy ny fandrafetana, sanda,
raikipohy na fanehoan-kevitra; ny **E** kosa mampandeha na manafoana ny famadihana andalana
sy tsanganana. Ny **Enter** mampihatra ny safidy, ary ny **Escape** manafoana. Miasa ihany koa
ireo litera ireo rehefa tazonina ny Alt amin’ny Windows, Linux na BSD.

Ny Escape mihemotra ambaratonga iray, ary ny Alt/F10 indray mivoaka amin’ny fitetezana
amin’ny fitendry. Atsahatra izany raha manindry amin’ny totozy, mikisaka eo amin’ny efijery
na mifindra varavarankely. Tsy manomboka izy rehefa manitsy soratra na mampiasa
varavarankely hafa. Ireo asa ao amin’ny Fandraisana sy ireo hitsin-dalana taloha voatanisa
eto ihany aloha no tohanana; mbola tsy vita ny baiko hafa sy ny fitetezana rehetra tsy
mampiasa totozy. Mety hatokan’ny mpitety tranonkala na ny tontolon’ny solosaina ho an’ny
meniony manokana ny Alt/F10.

### Diarin’ny fampandehanana

Soratan’ny rindrankajy eo amin’ny fivoahana mahazatra ho an’ny lesoka (`stderr`) sy ao amin’ny
`gridcraft.log` ny diarin’ny fampandehanana. Ao amin’ny laha-tahiry `logs` eo akaikin’ny
fikirakirana io rakitra io: `~/.config/gridcraft/logs` amin’ny Linux sy BSD
(na `$XDG_CONFIG_HOME/gridcraft/logs` raha voafaritra), `~/Library/Application Support/GridCraft/logs`
amin’ny macOS ary `%APPDATA%\GridCraft\logs` amin’ny Windows. Isaky ny manomboka ny app,
afindra ho `gridcraft.1.log` ny diarin’ny fampandehanana teo aloha, ary io afindra ho
`gridcraft.2.log`. Koa mbola hita ny diarin’ny fampandehanana tapaka tampoka; ampidiro miaraka
amin’ny tatitra momba ny lesoka ireo rakitra ireo. Voafetra ho 16 MiB ny haben’ny rakitra iray.
Ny crate an’i GridCraft dia mirakitra amin’ny ambaratonga `info`, ary ny hafa amin’ny `warn`.
Ny `RUST_LOG` no manova izany araka ny fomba `env_logger`, ohatra `RUST_LOG=debug` na
`RUST_LOG=warn,gridcraft_engine=debug`. Ny `*` amin’ny farany dia mandrakotra izay anarana
manomboka amin’io andian-tsoratra io: `gridcraft*=debug`. Raha voafaritra `GRIDCRAFT_NO_PREFS`
(tsy misy fikirakirana voatahiry), any amin’ny `stderr` ihany no soratana ny diary.

Ny fantsona `nightly-v1` kosa mitahiry izany rehetra izany ao amin’ny mombamomba azy manokana,
izay faritan’ny Launcher amin’ny `--launch-profile nightly-v1 --profile-root <dir>`.
Mandà tsy hanomboka ny kinova Nightly raha tsy misy io mombamomba io, ka tsy mikasika
ny fikirakirana, safidy na diarin’ny kinova milamina izy.

## Ho an’ny mpiasa mandeha ho azy

### MCP, CLI ary fantsona fanaraha-maso

```sh
gridcraft-cli mcp                                              # mpizara MCP: varavarankely misokatra rehefa alefa ny mpiasa IA
gridcraft-cli mcp --headless --automation-read-root /path/to/project --automation-write-root /path/to/project/out
gridcraft-cli eval '=XLOOKUP("b",{"a","b"},{1,2})'             # → 2
gridcraft-cli run --sample budget --cmd 'home.bold={"range":"B4:F4"}' --out budget.xlsx
gridcraft-cli cat budget.xlsx --range B4:F15                   # tabilao soratra voalahatra
gridcraft-cli commands --search chart                          # ny baiko sy ny masontsivana miaraka aminy
```

Tsy maintsy faritana ireo laha-tahiry roa efa misy mba hampiasana ny MCP tsy misy varavarankely.

Manome fitaovana toy ny `read_range`, `write_range`, `set_cell`, `evaluate_formula`,
`format_range`, `insert_chart`, `create_table`, `sort_range`, `filter` ary `execute_command`
(izay afaka mandefa ny baiko rehetra ao amin’ny GridCraft) ny mpizara MCP. Afaka mampiasa
ny totozy, fitendry sy varavarankely fifampiresahana ary maka sarin’ny efijery koa ny
fantsona fanaraha-maso amin’ny rindrankajy ho an’ny solosaina. Jereo [`docs/mcp.md`](docs/mcp.md),
[`docs/cli.md`](docs/cli.md) ary [`docs/control-protocol.md`](docs/control-protocol.md).

## Rafitra

Ny motera no fototry ny sehatr’asan’ny Cargo. Voalamina anaty sosona ireo crate, ary
`cargo xtask layers` no manamarina izany. Crate misaraka ny seha-pampiasa egui, ka azo
soloina tsy manova ny motera.

| Sosona | Crate |
|---|---|
| L0 | `core` (adiresy, sanda, lesoka, daty, famakiana angona ampidirina) · `numfmt` (kaody endri-isa) |
| L1 | `formula` (fizarana ho singa, famakafakana, famoahana raikipohy, fanitsiana fanondroana) · `functions` (tahirin’ny fiasa ho an’ny takelaka) |
| L2 | `model` (bokin’asa, takelaka, sela adika rehefa ovaina, endrika, tabilao, kisary…) · `calc` (fifampiankinana, fikajiana, matrisa miova habe) · `xlsx` (XLSX, CSV ary fampidirana angona XLSB sy ODS) |
| L3 | `chart` (fandaminana sy fandrafetana kisary tsy miankina amin’ny fitaovan’ny seha-pampiasa) |
| L5 | `engine` (fotoam-piasana, baiko, tantara, solaitra fanaovana dika, famenoana, fandaharana, sivana, famakiana sy fanoratana rakitra) |
| L6 | `ui-egui` (seha-pampiasa ho an’ny takelaka sy fantsona fanaraha-maso) · `mcp` (mpizara MCP) |
| L7 | `apps/gridcraft`, `apps/gridcraft-cli`, `apps/gridcraft-web` |

- **Fitsipika ho an’ny mpandray anjara sy mpiasa mandeha ho azy** (fampandrosoana tsy maka
  kaody, loharano, fisorohana fahatapahana ary fanamarinana): [`AGENTS.md`](AGENTS.md)
- **Loharano ampidirina ao amin’ny app:** voatanisa miaraka amin’ny fahazoan-dalana ny tsirairay ao amin’ny [`ATTRIBUTION.md`](ATTRIBUTION.md).
- **Famoahana:** kinova nosoniavina ho an’ny macOS, Windows, Linux, BSD ary tranonkala; jereo [`docs/releasing.md`](docs/releasing.md).

## Drafitra fampandrosoana

Ao amin’ny dingana **alfa** ny GridCraft. Efa azo tanterahina hatramin’ny farany ny asa
fototra, saingy mbola mila hatsaraina ny fahafahan’ny fitaovana, ny fitovian’ny vokatra sy
ny fifanarahana amin’ny rakitra. Mandrakotra 89% amin’ireo baiko mahazatra ao amin’ny bara
misy vakizoro voatanisa ao amin’ny [`docs/parity-checklist.md`](docs/parity-checklist.md)
sy fiasa mahazatra 514 ao amin’ny [`docs/function-parity.md`](docs/function-parity.md) izy.
Lisitry ny fiasa ampitahaina izany, fa tsy fanisana ny fiasa efa mandeha. Raha omena lanja
araka izay tena ilain’ny mpampiasa ny asa tsirairay, dia tombanana ho 50% ny fahavononany
amin’ny asa andavanandro. Ny laharam-pahamehana manaraka: fahamarinan’ny rakitra XLSX avy
amin’ny tena asa, bokin’asa lehibe dia lehibe sy fikajiana mifanindran-dalana, kisary
mandroso, soratra amin’ny rafitra fanoratra rehetra ary fampidirana `.xls`. Jereo ny
[ROADMAP.md](ROADMAP.md) ho an’ny dingana, tarehimarika ary tombana, ary
[`docs/gaps.md`](docs/gaps.md) ho an’ny asa voalahatra.

## Fisintomana

**Sintomy ao amin’ny GitHub ny GridCraft.** Ao amin’ny [kinova farany](https://github.com/storytold/gridcraft/releases/latest)
ireo rakitra voatanisa etsy ambany, ary ao amin’ny [kinova rehetra](https://github.com/storytold/gridcraft/releases)
ny kinova teo aloha sy ny fanamarihana momba azy. Ny `<ver>` amin’ny anaran-drakitra dia
soloin’ny laharan’ny kinova, ary `SHA256SUMS.txt` no mitanisa ny hasin’ny fanamarinana ny
rakitra tsirairay.

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (Intel/AMD 64 bit) | `gridcraft-<ver>-windows-x64.msi` | `gridcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy solosaina ARM hafa) | `gridcraft-<ver>-windows-arm64.msi` | `gridcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bit) | `gridcraft-<ver>-windows-x86.msi` | `gridcraft-<ver>-windows-x86-portable.zip` |

Voasonia ny rakitra fampidirana sy fanatanterahana. Manolotra hitsin-dalana eo amin’ny
birao ny MSI, saingy tsy voamarika mialoha io safidy io amin’ny fampidirana vaovao.

**Raha tsy misokatra amin’ny Windows ny app:** DirectX 12 ihany no atombony amin’ny
ankapobeny. Ny famelana an’i wgpu hanomboka OpenGL koa dia mety hampikatso mpamily karatra
sary sasany (`atio6axx.dll` an’ny AMD) alohan’ny hisehoan’ny varavarankely, ka miseho
vetivety ao amin’ny Task Manager ny app dia mikatona. Ny `WGPU_BACKEND` dia manolo ny
safidy mahazatra mba hamantarana ny lesoka (ohatra `dx12` na `vulkan`). Ao amin’ny
PowerShell, avy ao amin’ny laha-tahirin’ilay rakitra fanatanterahana:

```powershell
$env:WGPU_BACKEND = "vulkan"
& .\gridcraft.exe
Remove-Item Env:WGPU_BACKEND                     # avereno ny safidy mahazatra amin’ny fanombohana manaraka
```

Ny fanerena `gl` dia mety hamerina ilay fahatapahana amin’ny fitaovana voakasika, ary ny
`vulkan` dia mety hampikatso mpamily Intel UHD Graphics sasany (`igvk64.dll`, #120).
Tsy miova ny safidy mahazatra amin’ny macOS, Linux ary tranonkala.

**Raha miadana amin’ny solosaina Windows tranainy ny app, na tsy afaka manomboka ny DirectX 12:**
raha tsy mahita karatra sary misy mpamily mety ny DirectX 12, dia ny mpandrafitra sary
an’ny Windows mampiasa ny processeur amin’ny sary tsirairay ihany no atolony. Amin’izay
dia mampiasa OpenGL ho azy ny GridCraft; raha tsy manomboka ny mpandrafitra voalohany
dia andramany indray mandeha ilay iray hafa. Voarakitra ao amin’ny diary ny safidy
(andalana manomboka amin’ny `graphics:`). Ny `WGPU_BACKEND` mbola afaka manolo azy,
nefa tsy hanandrana safidy hafa intsony izy, ohatra `$env:WGPU_BACKEND = "gl"` na `"dx12"`.

Ny FXC ao anatin’ny Windows no manangona ny kaody fandrafetana sary DirectX 12, ka tsy
ilaina ny `dxcompiler.dll` na `dxil.dll`, ary tsy mahasakana ny fanombohana intsony ny
dika napetraky ny app hafa ao amin’ny `PATH` (“Parent device is lost”, #339).
Ny `$env:WGPU_DX12_COMPILER = "dxc"` (na `"auto"`) dia mamerina ny fomba DXC an’i wgpu
rehefa mamantatra lesoka.

### macOS

Raha misy `<arch>` ny anaran-drakitra dia fidio ny `aarch64` ho an’ny Apple silicon na `x86_64` ho an’ny Intel. Mety amin’izy roa ny `universal`.

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App ho an’ny Apple silicon sy Intel | `gridcraft-<ver>-macos-<arch>.dmg` | Voasonia sy nohamarinin’i Apple |
| Rindran-baiko ho an’ny Apple silicon sy Intel | `gridcraft-cli-<ver>-macos-<arch>.zip` | Voasonia sy nohamarinin’i Apple |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `gridcraft-<ver>-linux-x86_64.AppImage` | `gridcraft-<ver>-linux-aarch64.AppImage` | Azo alefa mivantana; havaozina amin’ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (rakitra `.zsync`) |
| Flatpak | `gridcraft-<ver>-linux-x86_64.flatpak` | `gridcraft-<ver>-linux-aarch64.flatpak` | Miasa anaty tontolo voafetra; `flatpak install --user <file>` |
| Debian/Ubuntu | `gridcraft-<ver>-linux-x86_64.deb` | `gridcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `gridcraft-<ver>-linux-x86_64.rpm` | `gridcraft-<ver>-linux-aarch64.rpm` | |
| Tahiry voafehy | `gridcraft-<ver>-linux-x86_64.tar.gz` | `gridcraft-<ver>-linux-aarch64.tar.gz` | Azo vahana na aiza na aiza |

#### Fonosana karakarain’ny vondrom-piarahamonina

Mpikambana ao amin’ny vondrom-piarahamonina no mikarakara ireo fonosana ireo fa tsy
ny ekipan’ny GridCraft, ary tsy mandinika azy ny tetikasa. Mandeha amin’ny maha-`root`
ny `ebuild` an’ny overlay rehefa ampidirina ny fonosana, ka vakio aloha izy vao manao `emerge`.

Amin’ny Gentoo, ny [overlay `::snakebyte`](https://github.com/switch87/snakebyte-overlay)
dia mamono ny kinova Linux ho `app-office/gridcraft-bin` (efa voaangona) sy
`app-office/gridcraft` (angonina avy amin’ny kaody). Misintona ny
`gridcraft-<ver>-linux-x86_64.tar.gz` avy amin’ny famoahana eto amin’ny tahiry
ny `gridcraft-bin`. Mandà ny rakitra ny Portage raha tsy mifanaraka amin’ny `Manifest`
an’ilay overlay. Hamarino fa io no tena rakitry ny famoahana alohan’ny hampidirana azy:
alao amin’ny `emerge --fetchonly`, ampiasao `sha256sum` ao amin’ny `DISTDIR` ary
ampitahao amin’ny `SHA256SUMS.txt` an’ilay famoahana.

```sh
emerge --ask --noreplace app-eselect/eselect-repository
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
# Mety ho laha-tahiry na rakitra iray ny package.accept_keywords
if [ -d /etc/portage/package.accept_keywords ]; then
  echo 'app-office/gridcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/gridcraft
else
  echo 'app-office/gridcraft-bin ~amd64' >> /etc/portage/package.accept_keywords
fi
emerge --fetchonly app-office/gridcraft-bin   # Hamarino ao amin’ny DISTDIR ilay rakitra araka ny voalaza etsy ambony
emerge --ask app-office/gridcraft-bin
```

### FreeBSD

Mitaky FreeBSD 15.1 na vaovao kokoa ny rakitra efa voaangona ankehitriny; tsy mifanaraka
amin’ny FreeBSD 14.x izy ireo.

| Kinova | Rakitra |
|---|---|
| x86_64 | `gridcraft-<ver>-freebsd-x86_64.tar.gz` |

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Tranonkala tsy mila motera mpizara | `gridcraft-web-<ver>.zip` | Mandeha amin’ny mpitety tranonkala maoderina; azo ampiantranoina amin’ny mpizara rakitra tsotra |

## Ny fianakaviana Crafting Apps

Anisan’ny **Crafting Apps** ny GridCraft: fitaovana famoronana maimaim-poana sy
misokatra loharano avy amin’ny ekipan’ny [ArtCraft](https://getartcraft.com/).
Samy nosoratana tamin’ny Rust hatrany am-piandohana izy ireo ary samy miasa mahaleo tena.

| | Rindrankajy | Ampiasaina amin’ny | Kaody | Fanazavana |
|:-:|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanitsiana sary: sosona, saron-tsary, soratra ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Fanaovana sary vektora | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanitsiana lahatsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tahirin-tsary sy fanodinana sary RAW | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Famakiana, fandaminana ary fiarovana PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sary mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fandaminana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana seha-pampiasa sy fanamboarana santionany azo andramana | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana lahatsoratra sy famoronana rakitra | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Firaketana sy fanitsiana feo | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelarana sy andian-tabilao fampisehoana | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana amin’ny alalan’ny solosaina | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Takelaka kajy sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Fandokoana ny endrika ivelan’ny singa 3D | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft Anything** | Jereo ny fiasan’ny rindrankajy iray, dia mamoròna ny anao | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | CAD 3D mifototra amin’ny masontsivana, avy amin’ny Tangency Labs (rindrankajin’ny vondrom-piarahamonina) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Sarimiaina vektora amin’ny lafiny roa | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famokarana sary sy lahatsary ampian’ny IA | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft Launcher** | Fitadiavana sy fampidirana ireo Crafting Apps | [GitHub: ArtCraft Launcher](https://github.com/storytold/craft-launcher) | [Kinova navoaka](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Fitadiavana, fampitahana ary fitantanana endri-tsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Gadona, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Akora vokarina araka ny fitsipika | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana modely ho an’ny fanapahana sy fanomanana azy | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ny [**ArtCraft**](https://getartcraft.com/) kosa no atrikasa fanaovana sary sy lahatsary
ampian’ny IA ho an’ny mpanakanto te hifehy tsara ny vokatra amboariny.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin’ny vondrom-piarahamonina ArtCraft ao amin’ny Discord" src="https://img.shields.io/badge/Midira%20ao%20amin%27ny%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Andao hiara-hamorona</h3>

<p align="center">
  Ao amin’ny Discord no mifaneraseran’ny mpanakanto isan-karazany: mpanao hosodoko,
  mpaka sary, mpanao kisary, mpanapa-dahatsary, mpandrafitra soratra ary izay mbola
  mikaroka ny zavatra tiany hamboarina. Zarao izay ataonao, mangataha fanampiana,
  lazao izay tsy mandeha na izay tianao ho vitan’ireto fitaovana ireto. Tongasoa
  ianao, na inona na inona sehatra iasanao ary na firy taona na firy no nanaovanao azy.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/gridcraft">GridCraft</a>
</p>

## Fahazoan-dalana sy fankasitrahana

Azo isafidianana ny fahazoan-dalana [MIT](LICENSE-MIT) na [Apache-2.0](LICENSE-APACHE)
ho an’ny GridCraft. Copyright (c) 2026 ny ekipan’ny ArtCraft sy ireo mpandray anjara amin’ny
GridCraft. Ao amin’ny [NOTICE](NOTICE) ny fanamarihana takina.

Samy mitazona ny fahazoan-dalana misokatra manokana ho azy ny endri-tsoratra, kisary, sary
ary loharano hafa ampidirina. Voatanisa miaraka amin’ny mpanoratra, loharano ary fahazoan-dalana
ny tsirairay ao amin’ny [ATTRIBUTION.md](ATTRIBUTION.md).

Ny kisarin’ny seha-pampiasa rehetra dia novolavolaina tao anaty kaody. Natao tamin’ny
GridCraft ihany koa ny bokin’asa santionany sy ny sarin’ny efijery rehetra eto.
Ny endri-tsoratra eo amin’ny rafitra no ampiasain’ny GridCraft raha tsy nampidirina ny
fonosana endri-tsoratra azo isafidianana.

Marika ara-barotra an’ny ekipan’ny ArtCraft ny anarana, soratra famantarana sy logo ao amin’ny
[`docs/brand/`](docs/brand/), ka tsy saron’ity fahazoan-dalana ity. Araka ny
[`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt), azo ampiasaina tsy ovaina
izy ireo, ary ao anatin’ity tahiry ity sy GridCraft ihany. Tsy maintsy esorina amin’ny fork
sy amin’ny kinova novaina ireo marika ireo.

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Noforonin’ny ekipan’ny <a href="https://getartcraft.com/">ArtCraft</a> sy ny vondrom-piarahamonina.</sub>
</p>
