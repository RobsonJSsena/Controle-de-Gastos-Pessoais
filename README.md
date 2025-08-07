1. Nome do Projeto:

Controle de Gastos Pessoais

2. Descrição curta:

Um programa simples em Go que ajuda pessoas a registrarem e analisarem suas receitas e despesas. Ideal para quem quer controlar suas finanças de forma prática e offline.

3. Funcionalidades:

Cadastro de receitas e despesas

Classificação por categoria

Edição e remoção de movimentações

Cálculo automático de saldo

Exportação para .txt e .csv

Interface de menu interativo simples

4. Diferenciais:

Leve e rápido

Funciona offline

Código aberto e personalizável

5. Tecnologias usadas:

Linguagem: Go (Golang)

Entrada/saída via terminal

Manipulação de arquivos .txt e .csv

Código fonte do APP:

 //Resumo do Projeto: Controle de Gastos Pessoais (v1.0)//

/*Funcionalidades da primeira versão:

1 - Adicionar gasto ou receita
2 - Listar todas as movimentações
3 - Calcular saldo atual
4 - Salvar dados em arquivo gastos.txt
5 Carregar dados do arquivo na inicialização*/

package main

import (
	"bufio"
	"encoding/csv"
	"fmt"
	"os"
	"os/exec"
	"strconv"
	"strings"
)

//struct que vai representar um gasto ou um receita//
type Movimento struct {
	Tipo      string
	Categoria string //Cada Movimento terá uam categoria associada//
	Descricao string
	Valor     float64
}

//slice para armazenar os movimentos //
 var movimentos []Movimento

func main(){
   menuPrincipal()
}


func limparTela(){
     cmd := exec.Command("cmd", "/c", "cls")
	 cmd.Stdout = os.Stdout
	 cmd.Run()
}


 func menuPrincipal(){
    limparTela() 
	//Carrega os dados do arquivo da inicialização//
	 movs, err := carregarMovimentosDoArquivo("dados.txt")
	  if err != nil {
		fmt.Println("Erro ao carregar os dados:", err)
	  } else {
		movimentos = movs
	  }
	
	  var opcao int

	 for {
		 fmt.Println("\n====== CONTROLE DE GASTOS PESSOAIS ======") 
		  fmt.Println("1 - Adicionar receita") 
		   fmt.Println("2 - Adicionar gasto") 
		    fmt.Println("3 - Listar movimentações") 
		     fmt.Println("4 - Ver Saldo Atual") 
		      fmt.Println("5 - Sair") 
		     fmt.Println("6 - Remover movimentação")
		    fmt.Println("7 - Editar movimentação")
		   fmt.Println("8 - Listar apenas receitas ou gastos")
		  fmt.Println("9 - Carregar movimentações de um arquivo")
		 fmt.Println("10 - Limpar todas as movimentações da memória (reset)")
		fmt.Println("11 - Ver total de receitas e de gastos separadamente")
	   fmt.Println("12 - Salvar movimentações com CSV")
		fmt.Println("Escolha uma opção")
	  fmt.Scanln(&opcao) 
	 
	switch opcao {
	case 1:
		adicionarMovimento("Receita")
	    aguardarEnter()
	
	case 2:
		adicionarMovimento("Gasto")
		aguardarEnter()
	
	case 3:
		listarMovimentacoes()
		aguardarEnter()
	
	case 4:
		 mostraSaldo()
		 aguardarEnter()
	
	case 5:
		//Salva os dados antes de sair//
		err := salvarMovimentosEmArquivos("dados.txt")
	     if err != nil {
		  fmt.Println("Erro ao salvar os dados", err)
		 }
	      fmt.Println("Saindo do programa. Até logo!")
		  return
	
	case 6:
		removerMovimentacao()
		aguardarEnter()
	
	case 7:
		editarMovimentacao()
		aguardarEnter()	
	
	case 8:
         listarReceitaOuGastos()
		
	case 9:
		fmt.Println("Digite o nome do arquivo para carregar (.txt ou .csv): ")
		
		reader := bufio.NewReader(os.Stdin)
		nomeArquivo, _ := reader.ReadString('\n')
		nomeArquivo = strings.TrimSpace(nomeArquivo)

		if strings.HasSuffix(nomeArquivo, ".csv") {
		  movs, err := carregarCSV (nomeArquivo) 
		  if err != nil {
			  fmt.Println("Erro ao carregar CSV:", err)
		   } else {
			 movimentos = movs
			  fmt.Println("Movimentações carregadas com sucesso do arquivo CSV!")
		   }
	     } else if strings.HasSuffix(strings.ToLower(nomeArquivo), ".txt") {
			movs, err := carregarMovimentosDoArquivo(nomeArquivo)
			if err != nil {
				fmt.Println("Erro ao carregar txt:", err)
			 } else {
				movimentos = movs
				fmt.Println("Movimentações carregadas com sucesso...")
			   } 
			 } else {
				fmt.Println("Formato de arquivo não suportado. Use .csv ou .txt")
		   }
	        aguardarEnter()	
   		
		case 10:
		movimentos = []Movimento{}
		err := salvarMovimentosEmArquivos("dados.txt")
		if err != nil {
			fmt.Println("Erro ao limpar o arquivo:", err)
		}else {
			fmt.Println("Arquivo 'dados.txt' também foi esvaziado.")
		}
		aguardarEnter()
	
	case 11:
		 calcularTotaisSeparados()	

	case 12:
		err := salvarComoCSV("movimentos.csv")
		 if err != nil {
			fmt.Println("Erro ao salvar como CSV", err)
		 }	 
		 aguardarEnter()
		default:					
	    fmt.Println("Opção inválida. Tente novamente.")
	   }	 
	}
}


func adicionarMovimento(tipo string) {
	fmt.Printf("\nInforme a descrição da %s com o valor (ex: Salário R$2600,00 ou Conta Celpe R$150,00):\n", tipo)
	
	scanner := bufio.NewScanner(os.Stdin)
	scanner.Scan()
	linha := strings.TrimSpace(scanner.Text())

	//Procurando por R$ na string//

	indiceRS := strings.LastIndex(linha, "R$")
	 if indiceRS == -1 {
		fmt.Println("Formato inválido. Use: Descrição R$valor")
		aguardarEnter()
		return
	 }
	
	 //Divide em descrição e valor//
	descricao := strings.TrimSpace(linha[:indiceRS])
	valorStr := strings.TrimSpace(linha[indiceRS+2:]) //pega tudo após "R$"//
	valorStr = strings.ReplaceAll(valorStr, ",", ".") //aceita vírgula
	
	valor, err :=  strconv.ParseFloat(valorStr, 64)
	if err != nil {
		fmt.Println("Valor inválido. Movimentação cancelada.")
		aguardarEnter()
		return
	} 
	
	movimento := Movimento{
		Tipo: tipo,
        Descricao: descricao,
	    Valor: valor,
	}   
	
	movimentos = append(movimentos, movimento) 
     fmt.Println("Movimentação adicionada com sucesso!")
}

func listarMovimentacoes(){
	limparTela()
	fmt.Println("\n====== LISTA DE MOVIMENTAÇÕES ======") 
	if len(movimentos) == 0 {
	   fmt.Println("\nNenhuma movimentação registrada.")
		return 
	}
    
	  for i, m := range movimentos {
		fmt.Printf("%d) [%s] %s %s - R$ %.2f\n", i+1, m.Tipo, m.Categoria, m.Descricao , m.Valor)
	 } 
}

    func mostraSaldo(){
		var totalReceitas, totalDespesas float64
   
		for _, m := range movimentos {
			  if strings.EqualFold(m.Tipo, "Receita") {
				totalReceitas += m.Valor
			} else if strings.EqualFold(m.Tipo,"Gasto") {
				totalDespesas += m.Valor
			}
		}
	    
		saldo := totalReceitas - totalDespesas

		fmt.Println("\n======= SALDO ATUAL =======")
		fmt.Printf("Total de receitas: R$ %.2f\n", totalReceitas)
		fmt.Printf("Total de gastos:   R$ %.2f\n", totalDespesas)
		fmt.Printf("Saldo disponível:  R$ %.2f\n", saldo)
		fmt.Println("=============================")
	
	}

  //adicionamos aguarder enter para que o menu só será exibido depois que o usuário ler a mensagem.//	
    func aguardarEnter(){
	fmt.Println("\nPressione Enter para continuar...")
	bufio.NewReader(os.Stdin).ReadBytes('\n')
}


//Função para salvar as informações do Menu//
func salvarMovimentosEmArquivos(nomeArquivo string) error {
	arquivo, err := os.Create(nomeArquivo)
    if err != nil {
		return err
	}

	defer arquivo.Close()

	for _, m := range movimentos {
		linha := fmt.Sprintf("%s;%s;%s;%.2f\n",m.Tipo, m.Categoria, m.Descricao, m.Valor )
		_, err := arquivo.WriteString(linha)
		 if err != nil {
			return err
		 }
	}
    fmt.Println("Movimentações salvas em:", nomeArquivo) 
	return nil 
}

//Função para carregar as informações no Menu//
func carregarMovimentosDoArquivo(nomeArquivo string) ([]Movimento, error) {
	var movimentos []Movimento  //limpa os dados atuais salvos, retornando apenas os salvos quando solicitado o apção 9//
	
	arquivo, err := os.Open(nomeArquivo)
	  if err != nil {
		  return movimentos, err
	 }
     defer arquivo.Close()
 
	leitorCSV := csv.NewReader(arquivo)
	leitorCSV.Comma = ';'
	leitorCSV.FieldsPerRecord =-1
	
	
	registros, err := leitorCSV.ReadAll()
    if err != nil {
	  return movimentos, err
	   }	
	  
	  for _, linha := range registros {
		if len(linha) < 4 {
		 continue // ignora linhas incompletas //
	   }
		valor, err := strconv.ParseFloat(strings.ReplaceAll(linha[3],",","."), 64)    
	     if err != nil {
			continue //ignora linhas com valor inválido//
		 }
	       
		    movimento := Movimento {
			Tipo:        strings.TrimSpace(linha[0]),
			Categoria:   strings.TrimSpace(linha[1]),
			Descricao:   strings.TrimSpace(linha[2]),
			Valor:       valor,
		   } 
		   movimentos = append(movimentos, movimento) 
		
		   }
	       return movimentos, nil
	     }

  //função da a opção de remover os movimentos adicionados//
  func removerMovimentacao() {
    if len(movimentos) == 0 {
	 fmt.Println("\nNenhuma movimentação para remover.")
	  return
	}

     fmt.Println("\n====== REMOVER MOVIMENTAÇÃO ======")
	  for i, m := range movimentos {
		fmt.Printf("%d [%s] %s - R$ %.2f\n", i+1, m.Tipo, m.Descricao, m.Valor)
	  } 

      var escolha int
	  fmt.Println("\nDigite o número da movimentação que deseja remover: ")
        _, err := fmt.Scanln(&escolha)
	     if err != nil || escolha < 1 || escolha > len(movimentos) {
		  fmt.Println("Opção inválida")
		   return
	   }

       indice := escolha - 1
	   movimentos = append(movimentos [:indice], movimentos[indice+1:]...)

	    fmt.Println("Movimentação removida com sucesso!")
   }

   func editarMovimentacao(){
	if len(movimentos) == 0 {
		fmt.Println("Nenhuma movimentação para editar.")
		return
	}
   
    listarMovimentacoes()

	var indice int
	fmt.Print("\nDigite o número da movimentação que deseja editar: ")
	fmt.Scanln(&indice)

    //Ajustar o indice para slice(começa do 0)//
	indice--

	//Verifica se o índice é válido//
	if indice < 0 || indice >= len(movimentos) {
		fmt.Println("Índice inválido.")
		return
	}


    //Mostra a movimentação atual//
	m := movimentos[indice]
	fmt.Printf("Movimentação atual: [%s] %s - R$ %.2f\n", m.Tipo, m.Descricao, m.Valor)

	//Solicitando nova descrição//
	fmt.Print("Nova Descrição (ou deixe em branco para manter): ")
	scanner := bufio.NewScanner(os.Stdin)
	scanner.Scan()
    novaDescricao := scanner.Text()

    if novaDescricao != "" {
		movimentos[indice].Descricao = novaDescricao
	}

    //Solicitando o valor//
	fmt.Print("Novo valor (ou digite 0 para manter): R$")
	var novoValor float64
	fmt.Scanln(&novoValor)

	if novoValor != 0 {
		movimentos[indice].Valor = novoValor
	}
    fmt.Println("Movimentação atualizada com sucesso!") 
}

//Usar ANSI (funciona melhor em terminais Unix/Linux/macOS)://
//func limparTela(){ 
//	fmt.Println("\033[H\033[2J")
//}  


//func esperarEnter(){
//     fmt.Print("\nPressione Enter para continuar...")	
//     bufio.NewReader(os.Stdin).ReadString('\n')
//	}


func listarReceitaOuGastos(){
	
	limparTela()    
	
	fmt.Println("Deseja ver apenas:")
	fmt.Println("1 - Receitas")
	fmt.Println("2 - Gastos")
	fmt.Println("Escolha uma opção: ")
	
	var escolha int
	var input string

	reader := bufio.NewReader(os.Stdin)
	input, _ = reader.ReadString('\n')
	input = strings.TrimSpace(input)
	escolha, _ = strconv.Atoi(input)
	
    var tipoBusca, titulo string

	switch escolha {
	case 1:
		 tipoBusca = "Receita"
		  titulo   = "Receitas"
	case 2:
		 tipoBusca = "Gasto"
		  titulo   = "Gastos"
	default:
		 fmt.Println("Opção inválida.")
		 return
	}
    
    fmt.Printf("\n====== LISTA DE %s ======\n", titulo)
	
	encontrou := false
	for i, m := range movimentos {
	 if strings.TrimSpace(m.Tipo) == tipoBusca {
			fmt.Printf("%d) [%s] %s - R$ %.2f\n", i+1, m.Tipo, m.Descricao, m.Valor)
			encontrou = true
		}
	}
    if !encontrou {
		fmt.Printf("Nenhuma %s encontrada.", strings.ToLower(titulo))
	}
    
   }

func calcularTotaisSeparados (){
	limparTela()

	var totalReceitas, totalGastos float64 

	for _, m := range movimentos {
		tipo := strings.ToLower(strings.TrimSpace(m.Tipo)) 
		 if tipo == "receita" {
		   totalReceitas += m.Valor 	 
		} else if tipo == "gasto"{
			totalGastos += m.Valor
		}	
      }
      fmt.Println("====== TOTAIS DE RECEITAS E GASTOS SEPARADOS ======")
	   fmt.Printf("Total de Receitas: R$ %.2f\n", totalReceitas)
	    fmt.Printf("Total de Gastos:   R$ %.2f\n", totalGastos)
      aguardarEnter()
    }
	
func salvarComoCSV(nomeArquivo string) error {
	arquivo, err := os.Create(nomeArquivo)
	if err != nil {
		return err
	}
     defer arquivo.Close()

	 //Cabeçalho//
    _, err = arquivo.WriteString("tipo, Descricao,Valor\n")
     if err != nil {
		return err
	  }
    
	  //Conteúdo//
	  for _, m := range movimentos {
		linha := fmt.Sprintf("%s,%s,%.2f\n", m.Tipo, m.Descricao, m.Valor)
		_, err := arquivo.WriteString(linha)
		if err != nil {
			return err
		}
	  } 
       fmt.Println("Movimentações salvas no arquivo CSv com Sucesso!")
	   return nil
	}	


	//função CarregarCSV completa e compatível com a struct Movimento//
	
	func carregarCSV(nomeArquivo string) ([]Movimento, error) {
         var movimentos []Movimento

		 arquivo, err := os.Open(nomeArquivo)
		  if err != nil {
			return movimentos, err
		  }
	     defer arquivo.Close() 
	    
		 leitorCSV := csv.NewReader(arquivo)
		 leitorCSV.Comma = ','
		 leitorCSV.FieldsPerRecord = -1

		 registros, err := leitorCSV.ReadAll()
		  if err != nil {
			return movimentos, err
		  }

	//Verifica se tem cabeçalho e pula a primeira linha//
	
	inicio := 0
	 if len(registros) > 0 && strings.ToLower(strings.TrimSpace(registros[0][0])) == "tipo" {
		inicio = 1
	 }
	 
	 for _, linha := range registros[inicio:] {
		if len(linha) < 3 {
			continue
		}
	  valor, err := strconv.ParseFloat(strings.TrimSpace(linha[2]), 64)
	   if err != nil {
		 continue
	   }
	   
	 mov := Movimento {
		Tipo:      strings.TrimSpace(linha[0]),
		Categoria: "",
		Descricao: strings.TrimSpace(linha[1]),
		Valor:      valor,
	 } 
	    movimentos = append(movimentos, mov)
	 
	}
	return movimentos, nil
}
