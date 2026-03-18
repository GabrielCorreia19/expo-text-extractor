# expo-text-extractor - Relatório de Documentação

## Índice

1. [Visão Geral](#visão-geral)
2. [Identificação do Pacote](#identificação-do-pacote)
3. [Como Funciona](#como-funciona)
4. [API](#api)
5. [Compatibilidade de Plataformas](#compatibilidade-de-plataformas)
6. [Requisitos](#requisitos)
7. [Instalação e Configuração](#instalação-e-configuração)
8. [Tipos de URI Suportados](#tipos-de-uri-suportados)
9. [Uso com expo-image-picker](#uso-com-expo-image-picker)
10. [Tratamento de Erros](#tratamento-de-erros)
11. [Vantagens](#vantagens)
12. [Desvantagens e Limitações](#desvantagens-e-limitações)
13. [Alternativas](#alternativas)
14. [Exemplo de Resposta](#exemplo-de-resposta)
15. [Problemas Conhecidos](#problemas-conhecidos)

---

## Visão Geral

**expo-text-extractor** é uma biblioteca para React Native/Expo que permite extrair texto de imagens usando OCR (Optical Character Recognition).

A biblioteca utiliza os mecanismos de OCR nativos de cada sistema operacional:
- **Android**: Google ML Kit
- **iOS**: Apple Vision Framework

Isso significa que não há processamento JavaScript para o OCR - todo o trabalho pesado é feito pelo sistema operacional nativo, garantindo alta performance e precisão.

---

## Identificação do Pacote

| Campo | Valor |
|-------|-------|
| **Nome no npm** | `expo-text-extractor` |
| **Versão atual** | 2.0.0 |
| **Repositório** | github.com/pchalupa/expo-text-extractor |
| **Licença** | MIT |
| **Autor** | pchalupa |
| **Criado em** | 2025-01-20 |

### Histórico de Versões

```
0.1.0 → 0.1.1 → 0.1.2 → 0.2.1 → 0.2.2 → 1.0.0 → 2.0.0 (atual)
```

---

## Como Funciona

### Android (Kotlin)

O módulo Android utiliza o **Google ML Kit Text Recognition**:

```kotlin
// Fonte: android/src/main/java/expo/modules/textextractor/ExpoTextExtractorModule.kt

val recognizer = TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)

recognizer.process(inputImage)
  .addOnSuccessListener { visionText ->
    // visionText.textBlocks contém todos os blocos de texto reconhecidos
    val recognizedTexts = visionText.textBlocks.map { it.text }
    promise.resolve(recognizedTexts)
  }
  .addOnFailureListener { error ->
    promise.reject(CodedException("err", error))
  }
```

**Dependência nativa**: `com.google.mlkit:vision-text`

### iOS (Swift)

O módulo iOS utiliza o **Apple Vision Framework**:

```swift
// Fonte: ios/ExpoTextExtractorModule.swift

let request = VNRecognizeTextRequest { (request, error) in
    guard let observations = request.results as? [VNRecognizedTextObservation] else {
        return promise.resolve([])
    }
    
    let recognizedTexts = observations.compactMap { observation in
        observation.topCandidates(1).first?.string
    }
    
    promise.resolve(recognizedTexts)
}

try requestHandler.perform([request])
```

**Framework nativo**: `Vision`

---

## API

A biblioteca expõe apenas **2 métodos** simples:

### 1. `isSupported`

Verifica se o dispositivo suporta extração de texto.

```typescript
import { isSupported } from 'expo-text-extractor';

if (isSupported) {
  console.log('OCR disponível neste dispositivo');
} else {
  console.log('OCR não suportado');
}
```

**Tipo**: `boolean` (constante)

### 2. `extractTextFromImage(uri: string): Promise<string[]>`

Extrai texto de uma imagem e retorna um array de strings.

```typescript
import { extractTextFromImage } from 'expo-text-extractor';

const texts = await extractTextFromImage("file:///path/to/image.jpg");
// texts = ["Texto linha 1", "Texto linha 2", ...]
```

**Parâmetros**:
| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `uri` | `string` | URI da imagem (file://, content://, ou caminho absoluto) |

**Retorno**: `Promise<string[]>` - Array de strings com os textos reconhecidos

---

## Compatibilidade de Plataformas

| Plataforma | Suportado | Observação |
|------------|-----------|------------|
| Android (dispositivo real) | ✅ | Testado |
| Android (emulador) | ✅ | Funciona |
| iOS (dispositivo real) | ✅ | Funciona |
| iOS (simulador) | ✅ | Funciona |
| **Web** | ❌ | Não suportado |

---

## Requisitos

| Requisito | Versão Mínima | Versão Testada |
|-----------|---------------|----------------|
| Expo SDK | 52+ | 54 |
| React Native | 0.76+ | 0.81.5 |
| expo | Qualquer | 54.0.33 |
| react | Qualquer | 19.1.0 |
| react-native | Qualquer | 0.81.5 |

### Importante: Development Build

Esta biblioteca **NÃO funciona no Expo Go**. É necessário criar um **development build** porque:

1. O Expo Go é um app sandbox com limitações
2. Não permite módulos nativos customizados
3. O OCR precisa de código nativo (ML Kit / Vision)

---

## Instalação e Configuração

### Passo 1: Instalar a biblioteca

```bash
npx expo install expo-text-extractor
```

### Passo 2: Gerar projetos nativos

```bash
npx expo prebuild
```

Este comando cria as pastas `android/` e `ios/` com o código nativo necessário.

### Passo 3: Rodar no dispositivo/emulador

```bash
# Android
npx expo run:android

# iOS
npx expo run:ios
```

### Configuração Adicional

Em projetos Windows com caminhos muito longos, pode ser necessário desativar a New Architecture no arquivo `android/gradle.properties`:

```properties
newArchEnabled=false
reactNativeArchitectures=arm64-v8a
```

---

## Tipos de URI Suportados

| Tipo | Exemplo | Android | iOS |
|------|---------|---------|-----|
| `file://` | `file:///storage/emulated/0/DCIM/image.jpg` | ✅ | ✅ |
| `content://` | `content://media/external/images/media/123` | ✅ | ✅ |
| Caminho absoluto | `/data/user/0/.../cache/image.jpg` | ✅ | ✅ |

> **Nota**: A biblioteca remove automaticamente o prefixo `file://` antes de processar.

---

## Uso com expo-image-picker

Exemplo completo de integração com `expo-image-picker`:

```typescript
import {
  launchCameraAsync,
  launchImageLibraryAsync,
  PermissionStatus,
  requestCameraPermissionsAsync,
  requestMediaLibraryPermissionsAsync,
} from 'expo-image-picker';
import { extractTextFromImage, isSupported } from 'expo-text-extractor';

export default function OCRScreen() {
  const handleImagePick = async () => {
    // Verificar permissão da galeria
    const { status } = await requestMediaLibraryPermissionsAsync();
    if (status !== PermissionStatus.GRANTED) {
      alert('Permissão da galeria negada');
      return;
    }

    // Selecionar imagem
    const result = await launchImageLibraryAsync({ mediaTypes: ['images'] });

    if (!result.canceled) {
      const uri = result.assets[0].uri;
      
      if (isSupported) {
        try {
          const texts = await extractTextFromImage(uri);
          console.log('Textos reconhecidos:', texts);
        } catch (error) {
          console.error('Erro ao extrair texto:', error);
        }
      }
    }
  };

  const handleCameraCapture = async () => {
    // Verificar permissão da câmera
    const { status } = await requestCameraPermissionsAsync();
    if (status !== PermissionStatus.GRANTED) {
      alert('Permissão da câmera negada');
      return;
    }

    // Tirar foto
    const result = await launchCameraAsync({ mediaTypes: ['images'] });

    if (!result.canceled) {
      const uri = result.assets[0].uri;
      
      if (isSupported) {
        const texts = await extractTextFromImage(uri);
        console.log('Textos reconhecidos:', texts);
      }
    }
  };

  return (
    <View>
      <Button title="Selecionar da Galeria" onPress={handleImagePick} />
      <Button title="Tirar Foto" onPress={handleCameraCapture} />
    </View>
  );
}
```

---

## Tratamento de Erros

### Erros Comuns e Soluções

| Erro | Causa | Solução |
|------|-------|---------|
| `Cannot find native module 'ExpoTextExtractor'` | Rodando no Expo Go | Usar development build com `npx expo prebuild` |
| `File not found: {uri}` | URI inválida ou arquivo não existe | Verificar se a imagem foi carregada corretamente |
| `isSupported = false` | Dispositivo não suporta OCR | Testar em outro dispositivo |
| `Filename longer than 260 characters` | Limite de caminho do Windows | Desativar New Architecture |

### Tratamento Recomendado

```typescript
try {
  const texts = await extractTextFromImage(uri);
  
  if (texts.length === 0) {
    console.log('Nenhum texto encontrado na imagem');
  } else {
    console.log('Textos reconhecidos:', texts);
  }
} catch (error) {
  if (error instanceof Error) {
    console.error('Erro ao extrair texto:', error.message);
  }
}
```

---

## Vantagens

1. **Simplicidade**: Apenas 2 métodos na API pública
2. **Performance**: Usa OCR nativo do sistema operacional (não JavaScript)
3. **Offline**: Não precisa de internet para funcionar
4. **Gratuito**: Não precisa de API key (diferente do Google Cloud Vision)
5. **Multi-plataforma**: Android e iOS com a mesma API JavaScript
6. **Confiável**: Usa tecnologias maduras (ML Kit e Vision)
7. **Leve**: Sem dependências externas de servidor

---

## Desvantagens e Limitações

1. **Não funciona no Expo Go**: Requer development build
2. **Não suporta Web**: Não há implementação para browsers
3. **Configuração limitada**: Não permite ajustar:
   - Idioma do OCR
   - Nível de acurácia
   - Timeout
4. **Retorna apenas texto bruto**: Não retorna:
   - Coordenadas dos blocos de texto na imagem
   - Níveis de confiança
   - Layout/formatação do documento
5. **Dependência de estado**: Funciona apenas quando o dispositivo tem OCR disponível

---

## Alternativas

### Para Web

| Biblioteca | Descrição | Custo |
|------------|-----------|-------|
| Tesseract.js | OCR em JavaScript puro | Gratuito |
| Google Cloud Vision | API de OCR do Google | Pago (gratuito até limite) |
| AWS Textract | OCR da Amazon | Pago |
| Azure Computer Vision | OCR da Microsoft | Pago (gratuito até limite) |

### Para React Native (outras opções)

| Biblioteca | Descrição |
|------------|-----------|
| react-native-ml-kit | OCR do ML Kit (alternativa similar) |
| expo-ml-kit-face-detector | Detecção facial com ML Kit |

---

## Exemplo de Resposta

### Input (imagem com texto)

```
┌─────────────────────────┐
│                         │
│    Olá, Mundo!          │
│    123.456              │
│                         │
│    Texto em português   │
│                         │
└─────────────────────────┘
```

### Output (array de strings)

```typescript
[
  "Olá, Mundo!",
  "123.456",
  "Texto em português"
]
```

Cada elemento do array representa um **bloco de texto** reconhecido pelo OCR. A biblioteca não garante a ordem dos blocos.

---

## Problemas Conhecidos

### Caminhos Longos no Windows

**Problema**: Erro `Filename longer than 260 characters` durante o build

**Solução**: Desativar a New Architecture no arquivo `android/gradle.properties`:

```properties
newArchEnabled=false
reactNativeArchitectures=arm64-v8a
```

### Expo Go Não Suporta Módulos Nativos

**Problema**: Erro `Cannot find native module 'ExpoTextExtractor'`

**Solução**: Criar um development build:
```bash
npx expo prebuild
npx expo run:android  # ou npx expo run:ios
```

### Arquivo Não Encontrado

**Problema**: Erro `File not found`

**Solução**: Verificar se:
- A URI está correta e completa
- O arquivo existe no caminho especificado
- As permissões de acesso ao arquivo foram concedidas

---

## Conclusão

**expo-text-extractor** é uma solução simples e eficiente para OCR em React Native/Expo. Ideal para casos de uso como:

- Leitura de documentos e contratos
- Digitalização de recibos
- Captura de dados de cartões de visita
- Leitura de placas e etiquetas
- Automação de preenchimento de formulários

Para projetos que necessitam de mais controle sobre o OCR ou suporte a web, considere alternativas como Tesseract.js ou APIs de nuvem.
