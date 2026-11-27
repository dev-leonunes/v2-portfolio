# Investigação: cortes na renderização mobile

Status: diagnóstico inicial; causa e correção ainda não confirmadas  
Prioridade: máxima  
Data: 2026-11-26

## Sintoma e evidências

Durante a rolagem no mobile, partes da página aparecem cortadas e uma área de cor sólida ocupa o restante da tela. Nas capturas, o corte atravessa a imagem e também uma linha de texto na seção Sobre. O problema continuou após a troca do vídeo dessa seção por uma imagem estática.

Capturas fornecidas: `/home/leo/Downloads/photo_2026-11-26_22-20-55.jpg` e `/home/leo/Downloads/photo_2026-11-26_22-20-54.jpg`. Esses arquivos estão fora do repositório e podem não estar disponíveis em outros ambientes.

## Diagnóstico inicial

O corte de conteúdo já parcialmente visível sugere uma possível falha de pintura ou composição durante a rolagem, mas as capturas não comprovam a causa. Foram identificados dois pontos para investigação:

- `src/app/globals.css`: o `body` usa gradientes com `background-attachment: fixed`. Testar se sua remoção afeta a renderização no dispositivo afetado.
- `src/components/animations/index.tsx`: o componente `Reveal` esconde blocos até receber uma notificação do `IntersectionObserver`. Isso pode atrasar a exibição de blocos inteiros, mas não explica por si só o corte no meio de conteúdo já visível.

Essas são hipóteses baseadas em inspeção estática, não causas comprovadas. A versão publicada não pôde ser acessada no ambiente de investigação por falha de resolução do endereço; não houve reprodução, trace ou medição de performance. A versão publicada e o código local precisam ser comparados antes de atribuir o sintoma ao código atual.

## Próximos testes

1. Reproduzir no iPhone afetado, registrando modelo, versão do iOS e Safari, URL e versão publicada, condições de rede, cache, orientação, posição e velocidade de rolagem. Registrar se a área volta a aparecer e após qual ação.
2. Comparar a mesma versão e as mesmas condições com uma variante temporária que remova apenas o fundo fixo. Repetir a rolagem e registrar o resultado.
3. Em teste separado, manter o fundo original e desativar apenas as animações `Reveal`; repetir as mesmas ações e comparar. Verificar também a preferência de movimento reduzido.
4. Se necessário, investigar pintura, composição e uso de memória com o Web Inspector do Safari conectado ao iPhone. Testar outros dispositivos e navegadores para delimitar o alcance do problema.
5. Corrigir somente após identificar evidência suficiente; repetir os testes no dispositivo afetado, verificar outras seções, temas e tamanhos de tela e registrar o resultado. Emulação de navegador não substitui a validação no Safari real.

Manter a tarefa aberta até que a correção esteja validada. As variantes devem ser comparáveis e não devem ser publicadas como solução definitiva sem confirmação.
