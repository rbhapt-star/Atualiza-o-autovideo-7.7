# AutoVídeo 7.7 — projeto Android completo

Este ZIP contém o projeto Android, a interface do app e um backend de integração com geração real de vídeo por IA.

## O que está incluído
- Gerador de vídeo a partir de foto + prompt usando o modelo `fal-ai/kling-video/v3/standard/image-to-video`.
- Acompanhamento da fila e reprodução/baixar MP4 gerado.\n- Conversão no backend para MP4 vertical 9:16 (corte central).
- Área de edições para YouTube, TikTok, Instagram, Facebook, Kwai, Shopee Vídeo e Mercado Livre Vídeo, com copiar/compartilhar.
- Módulo separado Compra com Clique para preparar instruções dos 9 blocos.
- Cadastro local de grupos.
- App Android em WebView, seletor de imagens e download para a pasta Filmes.
- GitHub Actions para compilar APK debug.

## Importante: para a geração real funcionar
O aplicativo não contém uma chave de API embutida. Isso é intencional para não expor sua chave dentro do APK.
Você precisa publicar o backend e configurar `FAL_KEY` como variável secreta do servidor. A geração de vídeos é um serviço externo, sujeito a créditos, cobrança e limites do provedor.

## Publicar backend
1. Crie um serviço web a partir da pasta `backend` (Dockerfile incluído).
2. Configure a variável de ambiente `FAL_KEY` com sua chave privada do provedor.
3. Configure `PUBLIC_BASE_URL` com a URL HTTPS pública do backend.\n4. Opcionalmente configure `FAL_MODEL` (padrão: `fal-ai/kling-video/v3/standard/image-to-video`).
5. Após publicar, copie a URL HTTPS do serviço.
6. No app, cole essa URL no campo “Endereço HTTPS do servidor de IA”.

Não coloque `FAL_KEY` no aplicativo Android nem em código público.

## Compilar APK no GitHub
1. Envie o conteúdo deste ZIP para um repositório GitHub.
2. Abra a aba Actions e execute “Build AutoVideo 7.7 APK” (ou faça push para main/master).
3. Baixe o artefato `AutoVideo-7.7-debug` da execução concluída.

## Compilar localmente
Requer JDK 17 e Gradle 8.9 instalado. O ZIP não inclui Gradle Wrapper; por isso use o Gradle instalado no computador:
```bash
gradle assembleDebug
```
APK: `app/build/outputs/apk/debug/app-debug.apk`

## Correções desta revisão
- Java `sourceCompatibility` e `targetCompatibility` definidos como 17.
- Kotlin `jvmTarget` definido como 17.
- Dependência `androidx.activity:activity-ktx:1.10.0` declarada para `ComponentActivity` e APIs de Activity Result.
- Workflow do GitHub Actions usa JDK 17 e Gradle 8.9.

## Limitações declaradas
- A geração IA real só funciona depois de configurar e publicar o backend com credencial válida e créditos no provedor.
- A aba de publicações cria textos iniciais editáveis localmente; não publica automaticamente nas redes.
- Os nove blocos são instruções independentes, não etapas obrigatórias do gerador de vídeo.
- O projeto ainda precisa de teste de build em ambiente Android/Gradle antes de ser considerado APK validado.\n- A conversão vertical usa corte central, podendo cortar partes de imagens/vídeos que não estejam compostos para 9:16. Prefira enviar foto vertical com o produto centralizado.
