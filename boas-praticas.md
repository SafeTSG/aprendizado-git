# Boas práticas de Git e GitHub

1. Crie uma branch com nome descritivo para cada mudança. Por exemplo, `feature/validar-estoque` identifica o objetivo do trabalho.
2. Organize os commits por alteração. Uma mensagem como “Impede retirada acima do saldo disponível” descreve o resultado para quem consultar o histórico.
3. Confira os arquivos com `git status` e as alterações preparadas com `git diff --staged`. Evite incluir credenciais, planilhas pessoais ou arquivos gerados.
4. Ao abrir um pull request no GitHub, descreva o problema e os testes realizados. Indique um caso que o revisor possa reproduzir com dados fictícios.
5. Confira os resultados dos testes e resolva os comentários da revisão antes de integrar a mudança à branch principal.
