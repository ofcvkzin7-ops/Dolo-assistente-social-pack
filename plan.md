# Dolo Assistente Social Packs — plano do MVP

## Objetivo
Criar um aplicativo mobile para organizar packs de samples, loops e presets sem IA. O foco é cadastrar packs rapidamente, manter capas consistentes e editar metadados úteis para encontrar e distribuir cada pack.

## Escopo
O MVP terá catálogo local de packs, busca, criação e edição. Cada pack terá nome, tipo, BPM, tom, versão, descrição, tags, contagem de arquivos e capa selecionável. Além das capas prontas, o formulário oferece seleção RGB com prévia e valor hexadecimal. O app também terá um chat com IA no servidor para sugerir nomes, descrições, tags e cores, sem alterar o catálogo automaticamente. Os dados dos packs ficam persistidos no dispositivo com AsyncStorage.

## Design
A direção escolhida é **Papel Digital**: planner editorial contemporâneo, com fundo creme quente (#F7F3EA), tinta escura (#17211D), coral de ação (#E9785B), cartões de papel e capas coloridas como elementos de identidade. A tipografia da interface usa DM Sans. A navegação é inferior e pensada para uso com uma mão.

## Estrutura técnica
- `app/(tabs)/index.tsx`: catálogo, busca, menu de edição e remoção.
- `app/(tabs)/create.tsx`: formulário de criação e edição, incluindo capa e metadados.
- `app/(tabs)/chat.tsx`: conversa com o assistente de packs.
- `components/audio-preview.web.tsx` e `components/audio-preview.native.tsx`: prévia de beat com um player por vez.
- `lib/pack-store.tsx`: tipos, estado e persistência local.
- `server/routers.ts`: procedimento tRPC seguro que chama o LLM integrado.
- `assets/images/*`: branding nativo.

## Limites do MVP
O chat usa IA para sugestões textuais, mas não gera áudio, não cria ZIP e não altera dados sem confirmação manual. Ainda não há upload real de arquivos, login, sincronização em nuvem ou publicação; a integração com seleção de ZIP, storage e compartilhamento pode entrar depois.

A prévia atual usa um beat demonstrativo local de quatro segundos. O componente já está separado por plataforma para trocar a fonte pelo `previewUrl` real de cada beat quando a importação de arquivos for adicionada.
