# STM32F407 Discovery — yerel geliştirme paketi

`com.local.stm32f407-discovery` / cihaz `STM32F407 Discovery (SWD)`
Hedef: `STMicroelectronics:stm32:Disco:pnum=DISCO_F407VG,upload_method=swdMethod`, çekirdek 2.12.0
(resmî STM32 paketiyle aynı sürüm).

Varsayılan pinler: `%IX0.0` → PA0 (USER butonu); çıkış önerileri PD12 yeşil, PD13 turuncu,
PD14 kırmızı, PD15 mavi LED (ör. `%QX0.0`–`%QX0.3`).
Analog pinler (PA1 / PB6) geçicidir.

## Geliştirme sürümünü çalıştırma (PowerShell)

```powershell
cd "$HOME\Desktop\openplc-editor"
fnm env --shell powershell | Out-String | Invoke-Expression
fnm use 22
$env:OPENPLC_DEV_ALLOW_UNSIGNED_PACKAGES = '1'   # yalnızca dev derlemesinde etkili
npm.cmd run dev
```

- Profil: `%APPDATA%\open-plc-editor-f407-dev` (`package.json` adı). Normal kurulumun profiline dokunulmaz.
- Bayrak yoksa imzasız paket kurulamaz ve proje açılırken imza taraması paketi profilden **siler**.
  Dev sürümünü her zaman bayrakla başlatın.
- Üretim derlemesinde `NODE_ENV` `production` olarak sabitlendiği için bayrak etkisizdir.

## Paketi kurma / güncelleme

```powershell
# .vpp = bu klasörün zip'i (manifest.json kökte)
Compress-Archive -Force -Path manifest.json,assets,hal,screens -DestinationPath $env:TEMP\stm32f407-discovery.zip
Move-Item -Force $env:TEMP\stm32f407-discovery.zip $env:TEMP\stm32f407-discovery.vpp
npm.cmd run build:cli:dev
npx electron ./openplc-cli.dev.js --cli packages install $env:TEMP\stm32f407-discovery.vpp
```

Arayüzden de kurulabilir: Device → paket yöneticisi → "Add from file…".

## Windows yol uzunluğu (MAX_PATH)

arm-none-eabi-gcc, `bits/c++config.h` dosyasını `bin/../lib/gcc/.../../../../` üzerinden arar.
`%APPDATA%\open-plc-editor-f407-dev\arduino\data` altında bu yol 269 karakter olur (sınır 259)
ve derleme `fatal error: bits/c++config.h: No such file or directory` ile durur. Bu nedenle dev
profilinin `User\arduino-cli.yaml` dosyasında `directories.data` kısa bir yola alındı:

```yaml
directories:
  data: 'C:\Users\meteh\oplc-f407\data'
```

Editör, kullanıcının elle değiştirdiği `directories` değerlerini ezmez.

## Komut satırından derleme

```powershell
npx electron ./openplc-cli.dev.js --cli compile <proje-klasörü> --target "STM32F407 Discovery (SWD)"
```

Projede kart seçilmiş ve `devices/pin-mapping.json` içinde PA0/PD12 eşlemesi olmalıdır.
Editör pinleri otomatik eklemez: Device → Pin Mapping → "+" ile ekleyin (manifest varsayılanları
açılır listede öneri olarak çıkar).

## Debug bağlantısı (USB-UART adaptörü)

Firmware, editörün debug protokolünü `Serial` = USART2 üzerinden 115200 baud ile sunar.
Bu kartta ST-LINK sanal COM portu (COM7) PA2/PA3'e bağlı değil; COM7 üzerinden yanıt gelmez.
3,3 V USB-UART adaptörü kullanın (5 V TTL kullanmayın):

| Adaptör | Discovery |
|---|---|
| RX  | PA2 (USART2 TX) |
| TX  | PA3 (USART2 RX) |
| GND | GND |

Adaptörün VCC'sini bağlamayın; kart ST-LINK USB'sinden beslenir. Editörde Communication Port
olarak adaptörün COM portunu seçip Connect'e basın.

## Karta yükleme (ST-LINK çalıştıktan sonra)

```powershell
& "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\STM32_Programmer_CLI.exe" `
  -c port=SWD mode=UR -w Baremetal.ino.bin 0x08000000 -v -rst
```
