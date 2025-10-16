# InspecRom - Sistema de Inspeção OAE

## Arquitetura & Propósito
**PWA híbrido offline-first** para inspeções de Obras de Arte Especiais (OAE). Opera como app web com capacidade de build para Android via Capacitor. Sistema funciona **completamente offline** para coleta de dados, com sincronização opcional.

## Stack Técnico Principal
- **Frontend**: HTML puro + Vanilla JS (sem frameworks)
- **Mobile**: Capacitor 7.x para builds Android
- **Storage**: `localStorage` como DB primário + `ExcelStorage` abstraction
- **UI**: CSS custom com tema azul/gradiente + Select2 para dropdowns
- **Servidor**: Python `http.server` básico (dev) + Node.js alternativo

## Estrutura de Dados Crítica

### Modelo de Inspeção
```javascript
// Cada inspeção tem ID format: `${rodovia}_${km}` (ex: "BR-101_123+400")
{
  id: string,
  dadosGerais: { /* 50+ campos incluindo coordenadas, características estruturais */ },
  contadores: { camera: number, drone: number }, // Auto-increment foto numbering
  registros: [ /* array de registros de anomalias */ ]
}
```

### Elementos & Anomalias
- **Elementos**: ~70 itens com siglas (P=Pilar, V=Vão, etc.) definidos em `ELEMENTOS_MAP`
- **Anomalias**: Codificadas por categoria (1.x=Concreto, 2.x=Metálica, 3.x=Pavimentação, 4.x=Apoios)
- **Localização**: Sistema `face/vão/vista/sentido_pista` para posicionamento preciso

## Fluxos de Desenvolvimento Essenciais

### Executar Desenvolvimento
```bash
python server.py          # Servidor recomendado (port 3000)
# OU
npm start                 # Alternativo via Capacitor
```

### Build Android
```bash
npm run build:android    # Cria APK release
npx cap open android      # Abre Android Studio
```

### Capacitor Mobile Features
- **Geolocalização**: Fallback web → Capacitor plugin
- **File System**: Exportação nativa + compartilhamento
- **SQLite**: Plugin disponível mas não usado (localStorage preferred)

## Convenções Específicas do Projeto

### Estado Global
`appState` object centraliza:
- `activeInspecaoId`: Inspeção atual
- `editingRecordId`: Registro em edição
- `db`: Cache completo do localStorage

### Foto Numbering System
- Contadores automáticos separados para `camera` e `drone`
- Numeração sequencial per-inspeção: início + quantidade = range
- Auto-increment após save de registro

### Tabs & Validação
1. **Inspeções**: Gerenciamento master
2. **Dados**: Required before other tabs
3. **Registros**: Core data entry
4. **Características**: Metadata estrutural 
5. **Via/Sinalização**: Condições rodoviárias
6. **Anomalias**: Resumo auto-gerado

### Excel Integration Patterns
- **Template download**: Estrutura pré-definida multi-abas
- **Import**: Parse Excel → `ExcelStorage.importFromExcel()`
- **Export**: Multi-sheet com backup JSON completo
- **Offline**: localStorage como source of truth

## Debugging & Troubleshooting

### Common Issues
- **Tabs disabled**: Check `appState.activeInspecaoId` exists
- **Photo counter**: Verify `ins.contadores[tipo]` update after save
- **Select2**: Call `reinicializarSelects()` after DOM changes
- **Capacitor**: Native vs web detection via `window.Capacitor?.isNativePlatform?.()`

### Key Files for Debugging
- `js/excel-storage.js`: Data persistence & Excel I/O
- `js/init.js`: Select2 initialization 
- `js/capacitor-init.js`: Native platform features
- `index.html:2000+`: Main application logic (large embedded script)

### Storage Inspection
```javascript
// Browser console
JSON.parse(localStorage.getItem('INSPECOES_DATA'))
appState.db  // Current state
```

## Development Workflow Specifics

### Adding New Anomalias
1. Update `<optgroup>` in `index.html` anomalia select
2. Add to category filter via `data-category` attribute
3. Update `requiresAbertura()` if needs aperture measurement

### Form Validation Rules
- **Elemento + Número**: Always required
- **Abertura (W)**: Required for fissures/cracks (`requiresAbertura()`)
- **Pista elements**: Show sentido_pista field + face options change
- **Area calculation**: Auto-show hint for "fissuras mapeadas"

### PWA Installation
- Service worker in root `/service-worker.js`
- Install button shows on `beforeinstallprompt`
- Manifest at `/manifest.json`

## Specific Integration Points

### LocalStorage → Excel Export
Backup JSON sempre incluído para round-trip reliability. Multi-sheet structure:
- **Dados Gerais**: Metadata básico
- **Características**: Estrutural details  
- **Via_Sinalização**: Road conditions
- **Registros**: Core anomaly data
- **Backup**: Full JSON for re-import

### Select2 Pattern
Custom wrapper em `select-utils.js`. Reinicialização necessária após DOM manipulation:
```javascript
setTimeout(() => reinicializarSelects(), 0);
```

### Offline-First Philosophy
Todas operações funcionam sem rede. Export tenta métodos nativos first, fallback para web download. Import/export mantém compatibilidade com Excel para integração externa.