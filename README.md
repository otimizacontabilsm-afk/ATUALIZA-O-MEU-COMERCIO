# Meu Comércio · atualizações

Aqui fica só o instalador da versão mais nova do Meu Comércio e o arquivo `atualizacao.json`, que o sistema
instalado nas lojas confere. Não tem código do sistema aqui.

O `atualizacao.json` é assinado digitalmente: o sistema recusa qualquer atualização sem a assinatura certa.

Versão atual: **0.2.36** (2026-12-31)
- Cancelar venda recebida em dinheiro, PIX ou cartão agora pede o seu caixa aberto: o valor devolvido sai dele e fica registrado
- Entrega a cobrar e armação de O.S. da ótica ficam separadas: o caixa não vende a mesma unidade. Não dê mais baixa à mão ao separar
- Marcar entrega a cobrar agora exige ter o produto no estoque (menos para quem deixa vender com estoque negativo)
- Duas pessoas com o mesmo nome têm caixas separados, e só quem é administrador no cadastro tem os poderes de administrador
- Estoque: o mesmo produto em duas linhas da venda é somado, e a venda por peso não erra mais por casas decimais
- Não aceita mais dois fornecedores com o mesmo CNPJ, nem vencimento em dia que não existe
- Nota de serviço (NFS-e) cancelada não vai mais para o contador nem no "Baixar XML do mês"
- Atualize antes de 01/01/2027: a devolução ao fornecedor com ICMS-ST segue a regra nova do Simples a partir desse dia
