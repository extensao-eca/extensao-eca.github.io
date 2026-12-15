# Portal complementar de extensão ECA

[Visitar o portal complementar](https://extensao-eca.github.io/) · [Página oficial do curso no IFSP](https://hto.ifsp.edu.br/index.php/cursos/99-institucional/curso-engenharia-de-controle-e-automacao-eca/1158-eca)

Este site reúne as ações de extensão do curso de Engenharia de Controle e Automação do IFSP Câmpus Hortolândia. A página institucional do curso continua sendo a referência oficial. Os menus institucionais reproduzidos aqui são ilustrativos.

## Versão publicada

A versão inicial deriva da V5 aprovada, tag `v1.0.0`. A identificação pública substitui a indicação de protótipo no título estático e dinâmico, no rótulo da barra de acessibilidade e no aviso do rodapé. O layout, os ícones, os históricos e o comportamento de navegação são os da versão aprovada.

## Atualização por responsáveis pela publicação

1. No repositório público, atualize `main` com `git pull --ff-only` e confira se a árvore está limpa. Use uma nova tag aprovada da fonte de referência, mantida em cópia separada.
2. Exporte somente o HTML dessa tag. Por exemplo, a partir desta pasta, defina `VERSAO` com o nome da nova tag e execute `git -C ../portal-extensao show "${VERSAO}:index.html" > /tmp/eca-revisao.html`. Confira o resultado antes de substituir o arquivo público.
3. Mantenha a identificação de portal complementar nos quatro pontos acima e confira o link oficial. Atualize a referência de versão neste README. Preserve a página autocontida e não copie histórico, entregas, anexos ou documentos internos.
4. Confira o diff e abra a página localmente. Teste os seis cards, a volta pelo teclado, o contraste, as duas ações da Horta e os links de sites e repositórios. Confirme que a documentação pendente de Baja continua identificada enquanto não houver nova aprovação.
5. Registre apenas `index.html` e `README.md` com `git add -- index.html README.md`. Confira `git diff --cached`, faça o commit e envie com `git push origin main`. O Pages usa a raiz de `main`.
6. Aguarde a conclusão da publicação e confira a URL pública, os cards e os destinos. Para reverter, use `git revert` no commit da atualização e envie a reversão sem reescrever o histórico.
