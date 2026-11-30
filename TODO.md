# Dolo Assistente Social Packs — resultados

## Catálogo de packs
- [x] A tela inicial lista packs salvos com capa, nome, tipo, versão e quantidade de arquivos.
- [x] A pessoa consegue buscar packs pelo nome, tipo ou tags.
- [x] A pessoa consegue excluir um pack localmente.

## Capas e metadados
- [x] O formulário permite escolher uma capa visual entre opções prontas.
- [x] O formulário permite definir uma capa personalizada com valores R, G e B de 0 a 255, prévia e hexadecimal.
- [x] O formulário permite editar nome, tipo, BPM, tom, versão, descrição, quantidade de arquivos e tags.
- [x] A capa escolhida e os metadados aparecem no cartão do catálogo.

## Persistência e restrições
- [x] Os packs persistem localmente durante o uso do MVP.
- [x] O app mantém o catálogo local e não exige conta para o fluxo principal.
- [x] A estrutura fica preparada para adicionar upload de ZIP e armazenamento em nuvem no futuro.

## Chat com IA
- [x] Existe uma aba Chat AI com mensagens em português e sugestões rápidas.
- [x] O servidor chama o modelo integrado GPT-5 Mini sem expor chaves no aplicativo.
- [x] O assistente ajuda com nomes, descrições, tags e cores RGB sem alterar o catálogo automaticamente.

## Prévia de áudio
- [x] O catálogo possui play/pause e progresso para a prévia demonstrativa de um beat.
- [x] A implementação web usa HTMLAudioElement e a implementação nativa usa expo-audio.
- [ ] Conectar a prévia ao arquivo real de cada beat após a importação de ZIP e geração de previews.

## Próxima etapa
O MVP ainda usa capas prontas e contagem de arquivos como catálogo visual. O próximo incremento pode adicionar seleção real de imagem, importação de ZIP e gerenciamento individual dos arquivos do pack.
