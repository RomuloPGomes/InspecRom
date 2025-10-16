# 📱 APK InspecRom v1.0 - Referência

## 📦 Arquivo APK Disponível
- **Nome Original**: `InspecRom_v1.0_com_fotos_gastos.apk`
- **Tamanho**: 27.8 MB
- **Data Compilação**: 16/10/2025 23:11
- **Versão**: 1.0 (Debug Build)

## 📋 Localização
O arquivo APK não está incluído no repositório Git devido ao tamanho (27.8 MB).

### Como Obter o APK:
1. **Compilar localmente**:
   ```bash
   npm run build:web
   npx cap sync android
   cd android && ./gradlew assembleDebug
   ```

2. **Contatar o desenvolvedor** para obter o arquivo compilado

## ✨ Funcionalidades Incluídas
- ✅ Sistema completo de inspeção OAE
- ✅ Relatórios de gastos com fotos (HTML)
- ✅ Exportação Excel tradicional
- ✅ Sistema offline completo
- ✅ Correções de exportação implementadas

## 📋 Logs da Compilação
```
✔ Copying web assets from www to android/app/src/main/assets/public
✔ Creating capacitor.config.json in android/app/src/main/assets
✔ Updating Android plugins
[info] Found 4 Capacitor plugins for android:
       @capacitor-community/sqlite@7.0.1
       @capacitor/geolocation@7.1.5
       @capacitor/filesystem@7.1.4
       @capacitor/share@7.0.2
```

## 🔧 Requisitos do Sistema
- **Android**: 5.0+ (API 21)
- **Armazenamento**: 50 MB livres
- **Permissões**: Câmera, Localização, Armazenamento

Consulte `README_APK.md` para instruções completas de instalação e uso.