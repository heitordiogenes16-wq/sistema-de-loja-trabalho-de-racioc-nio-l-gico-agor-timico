# sistema-de-loja-trabalho-de-racioc-nio-l-gico-agor-timico
"use strict";

// ===== LISTA DE VARIÁVEIS =====
let produtos = [];
let estoques = [];
let precos = [];
let custos = []; // custo total de cada produto (custo unitário * estoque)
let destinosvalido = ['jaguaribe', 'fortaleza', 'joao pessoa'];
let gastos = 2000;
let vendas = 0;

// ===== FUNÇÕES DO SISTEMA =====

// VALIDAR VALORES
function validar(mensagem, inteiro = true) {
  let valor = Number(prompt('digite o valor de ' + mensagem + ':'));
  // valor != valor só é verdadeiro quando valor é NaN (não é número)
  while (valor != valor || valor <= 0 || (inteiro && valor % 1 != 0)) {
    if (inteiro) {
      valor = Number(prompt('digite um valor inteiro maior que zero:'));
    } else {
      valor = Number(prompt('digite um valor maior que zero:'));
    }
  }
  return valor;
}

// CADASTRAR PRODUTOS
function cadastrar() {
  let quantidade = validar('quantidade de produtos a cadastrar', true);
  for (let i = 1; i <= quantidade; i++) {
    let produto = prompt('nome do produto ' + i + ':');
    let estoque = validar('estoque', true);
    let preco = validar('preço', false);
    let custo = validar('custo para adquirir esse produto (por unidade)', false);

    produtos[produtos.length] = produto;
    estoques[estoques.length] = estoque;
    precos[precos.length] = preco;
    custos[custos.length] = custo * estoque;
    gastos += custo * estoque;
  }
  console.log('cadastro feito com sucesso');
}

// REMOVER / ALTERAR PRODUTOS
function remover() {
  if (produtos.length == 0) {
    console.log('Não há produtos cadastrados');
    return;
  }

  console.log('PRODUTOS:');
  for (let k = 0; k < produtos.length; k++) {
    console.log((k + 1) + ' - ' + produtos[k]);
  }

  let posicao = validar('número do produto a ser alterado da lista', true);
  while (posicao > produtos.length) {
    posicao = validar('número do produto (existente na lista)', true);
  }
  let indice = posicao - 1;

  let escolha = Number(prompt('o que o senhor deseja fazer ?\ndigite 1 para remover o produto como um todo\ndigite 2 para alterar estoque\ndigite 3 para alterar preço (aumento ou desconto)'));

  switch (escolha) {
    case 1: {
      // puxa cada item uma posição para trás, sobrescrevendo o removido
      for (let j = indice; j < produtos.length - 1; j++) {
        produtos[j] = produtos[j + 1];
        estoques[j] = estoques[j + 1];
        precos[j] = precos[j + 1];
        custos[j] = custos[j + 1];
      }
      // diminui o tamanho dos arrays, descartando o último (que ficou duplicado)
      let novotamanho = produtos.length - 1;
      produtos.length = novotamanho;
      estoques.length = novotamanho;
      precos.length = novotamanho;
      custos.length = novotamanho;
      console.log('remoção feita com sucesso');
      break;
    }
    case 2: {
      let opcao = Number(prompt('digite 1 se desejar aumentar ou 2 para diminuir:'));
      while (opcao != 1 && opcao != 2) {
        opcao = Number(prompt('digite 1 se desejar aumentar ou 2 para diminuir:'));
      }
      let antigo = estoques[indice];
      if (opcao == 1) {
        let mudanca = validar('número a ser acrescentado no estoque', true);
        estoques[indice] = antigo + mudanca;
        console.log('aumento de', (mudanca * 100) / antigo, '%');
      } else {
        let mudanca = validar('número a ser removido do estoque', true);
        while (mudanca > antigo) {
          mudanca = validar('número a ser removido (no máximo ' + antigo + ')', true);
        }
        estoques[indice] = antigo - mudanca;
        console.log('redução de', (mudanca * 100) / antigo, '%');
      }
      break;
    }
    case 3: {
      let opcao = Number(prompt('digite 1 se desejar aumentar ou 2 para diminuir:'));
      while (opcao != 1 && opcao != 2) {
        opcao = Number(prompt('digite 1 se desejar aumentar ou 2 para diminuir:'));
      }
      let antigo = precos[indice];
      if (opcao == 1) {
        let mudanca = validar('valor a ser acrescentado no preço', false);
        precos[indice] = antigo + mudanca;
        console.log('aumento de', (mudanca * 100) / antigo, '%');
      } else {
        let mudanca = validar('valor a ser removido do preço', false);
        while (mudanca >= antigo) {
          mudanca = validar('valor a ser removido (menor que ' + antigo + ')', false);
        }
        precos[indice] = antigo - mudanca;
        console.log('desconto de', (mudanca * 100) / antigo, '%');
      }
      break;
    }
    default:
      console.log('opção inválida');
  }
}

// LUCRO
function lucro() {
  let resultado = vendas - gastos;
  if (resultado > 0) {
    return 'lucro de R$ ' + resultado;
  } else if (resultado == 0) {
    return 'valor neutro, nem lucro nem prejuízo';
  } else {
    return 'prejuízo de R$ ' + (resultado * -1);
  }
}

// MOSTRAR ESTOQUE
function mostrarestoque() {
  console.log('LISTA DO ESTOQUE');
  if (produtos.length == 0) {
    console.log('Não há produtos cadastrados');
    return;
  }
  for (let h = 0; h < produtos.length; h++) {
    console.log('produto:', produtos[h]);
    console.log('quantidade em estoque:', estoques[h]);
    console.log('preço', precos[h], 'R$');
    if (estoques[h] <= 5) {
      console.log('status: perto de esgotar');
    } else {
      console.log('status: longe de esgotar');
    }
  }
}

// REALIZAR VENDAS
function vender() {
  if (produtos.length == 0) {
    console.log('Não há produtos cadastrados');
    return;
  }

  let vendidos = validar('número de produtos diferentes a serem vendidos', true);

  for (let i = 1; i <= vendidos; i++) {
    let nome = prompt('nome do produto a ser vendido:');
    let unidades = validar('unidades a serem vendidas', true);

    // procura o produto na lista
    let indicevenda = -1;
    for (let r = 0; r < produtos.length; r++) {
      if (produtos[r] == nome) {
        indicevenda = r;
      }
    }

    if (indicevenda == -1) {
      console.log('esse produto não existe, volte no menu para fazer corretamente o processo');
    } else if (unidades > estoques[indicevenda]) {
      console.log('quantidade indisponível (estoque: ' + estoques[indicevenda] + ')');
    } else {
      estoques[indicevenda] -= unidades;
      vendas += precos[indicevenda] * unidades;
      console.log('venda feita com sucesso');
      console.log(lucro());
    }
  }
}

// FRETE
function calcularfrete() {
  let distancia = validar('distância em km', false);
  let peso = validar('peso da encomenda', false);
  let taxafixa = validar('taxa fixa', false);
  let valorporkg = validar('valor por kg', false);
  let valorporkm = validar('valor por km', false);
  return taxafixa + valorporkg * peso + valorporkm * distancia;
}

// REALIZAR ENTREGAS
function entregas() {
  let destino = prompt('destino da encomenda, digite tudo minúsculo e sem acento:');

  // verifica se o destino já está cadastrado
  let javisto = false;
  for (let w = 0; w < destinosvalido.length; w++) {
    if (destinosvalido[w] == destino) {
      javisto = true;
    }
  }

  if (javisto) {
    console.log('DESTINO JÁ CADASTRADO');
  } else {
    console.log('DESTINO AINDA NÃO CADASTRADO, SERÁ ADICIONADO');
    destinosvalido[destinosvalido.length] = destino;
  }

  let custo = validar('custo da entrega', false);
  let frete = calcularfrete();
  console.log('frete de R$', frete);
  gastos += custo;
  vendas += frete;
  console.log(lucro());
}

// ===== MENU INTERATIVO =====
function menu() {
  const texto = 'O QUE O SENHOR DESEJA FAZER ?\n1-CADASTRAR PRODUTOS\n2-REMOVER PRODUTOS\n3-ANALISAR ESTOQUE\n4-ANALISAR LUCROS E PREJUIZOS\n5-REALIZAR VENDAS/ENTREGAS\n6-ENCERRAR O SISTEMA';

  console.log('BEM VINDO AO SEU SISTEMA PESSOAL DE GESTÃO DE LOJA');
  let opcao;

  do {
    console.log(texto);
    opcao = Number(prompt('digite a sua escolha:'));
    while (opcao != opcao || opcao <= 0 || opcao % 1 != 0 || opcao >= 7) {
      opcao = Number(prompt('digite uma opção válida:'));
    }

    switch (opcao) {
      case 1:
        cadastrar();
        break;
      case 2:
        remover();
        break;
      case 3:
        mostrarestoque();
        break;
      case 4:
        console.log(lucro());
        for (let c = 0; c < produtos.length; c++) {
          console.log('custo de', produtos[c] + ':', custos[c], 'R$');
        }
        break;
      case 5:
        vender();
        entregas();
        break;
      case 6:
        console.log('SISTEMA ENCERRADO');
        break;
    }
  } while (opcao != 6);
}

menu();
