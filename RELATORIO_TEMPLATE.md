# Relatório: Mini-Projeto 1 - Quebra-Senhas Paralelo
Alunos: Theo Villar(10437135), Felipe Matos (10434643), Caio Vinicius(10425763), Alexandre Toledo Ponton - (10426978) 
---
## 1. Estratégia de Paralelização

**Como você dividiu o espaço de busca entre os workers?**

Nossa estratégia foi tentar dividir o trabalho de forma equitativa, calculando primeiro o número total de combinações possíveis para o tamanho da senha e o conjunto de caracteres fornecidos. Dividimos esse espaço de busca total pelo número de workers, garantindo que cada um tivesse um pedaço de tamanho similar. Para garantir que a divisão, os primeiros workers receberam uma combinação extra para lidar com o resto da divisão. Usamos uma função auxiliar para converter o índice numérico inicial e no final de cada pedaço de trabalho em uma string de senha, que era então passada para o worker.

**Código relevante:** Cole aqui a parte do coordinator.c onde você calcula a divisão:
```c
long long total_space = calculate_search_space(charset_len, password_len);
long long passwords_per_worker = total_space / num_workers;
long long remaining = total_space % num_workers;

long long start_index = 0;
for (int i = 0; i < num_workers; i++) {
    long long piece_size = passwords_per_worker;
    if (i < remaining) piece_size++;
    
    char start_pass[password_len + 1], end_pass[password_len + 1];
    
    long long end_index = start_index + piece_size - 1;
    if (end_index >= total_space) {
        end_index = total_space - 1;
    }
    
    index_to_password(start_index, charset, charset_len, password_len, start_pass);
    index_to_password(end_index, charset, charset_len, password_len, end_pass);
    /* ... criação do processo worker ... */

    start_index += piece_size;
}
```

## 2. Implementação das System Calls

**Descreva como você usou fork(), execl() e wait() no coordinator:**

ara criar a paralelização, usamos um laço for no coordinator que, a cada iteração, chamava fork() para criar um novo processo filho. Se o pid retornado fosse zero (processo filho), usávamos execl() para substituir o código do processo pelo nosso programa worker, passando todos os argumentos necessários (hash, intervalo de busca, etc.). No processo pai, o pid do filho era armazenado em um array. Após a criação de todos os workers, um novo laço com a função wait() era executado para aguardar a finalização de cada um dos processos filhos. Isso nos permitiu evitar processos "zumbis" e garantir que o coordinator só verificasse o resultado após a conclusão de todas as buscas.

**Código do fork/exec:**
```c
for (int i = 0; i < num_workers; i++) {
    // ... cálculo de start_pass e end_pass ...
    pid_t pid = fork();
    if(pid < 0){
        perror("Erro ao criar worker");
        exit(1);
    }
    if(pid == 0){
        // processo filho executa worker
        char worker_id_str[10];
        char password_len_str[10];
        
        sprintf(worker_id_str, "%d", i); 
        sprintf(password_len_str, "%d", password_len);
        
        execl("./worker", "./worker",
              target_hash,
              start_pass,
              end_pass,
              charset,
              password_len_str,
              worker_id_str,
              NULL);
        perror("Erro ao executar worker");
        exit(1);
    } else {
        // processo pai armazena PID
        workers[i] = pid;
    }
}
// esperar todos os workers
for(int i = 0; i < num_workers; i++){
    int status;
    waitpid(workers[i], &status, 0);
}

---

## 3. Comunicação Entre Processos

**Como você garantiu que apenas um worker escrevesse o resultado?**
A comunicação entre os processos foi feita por um arquivo de texto( password_found.txt). Para evitar uma condição de corrida onde múltiplos workers tentam escrever ao mesmo tempo, usamos um mecanismo de escrita atômica. Quando um worker encontra a senha, ele tenta abrir o arquivo usando open() com as flags O_CREAT e O_EXCL. A flag O_EXCL é a chave: se o arquivo já existir, a chamada open() falha. Isso garante que apenas o primeiro worker a encontrar a senha consegue criar e escrever no arquivo, enquanto os outros simplesmente detectam que o arquivo já existe e encerram a sua busca.

**Como o coordinator consegue ler o resultado?**

Depois de aguardar a finalização de todos os workers com wait(), o coordinator tenta abrir e ler o arquivo password_found.txt. Se a tentativa for bem-sucedida, ele lê a primeira linha que contém o ID do worker e a senha encontrada. Usamos sscanf() para fazer o parse dessa string, extraindo as informações. Caso o arquivo não exista, o coordinator conclui que nenhum worker encontrou a senha e exibe uma mensagem informando o usuário.

---

## 4. Análise de Performance
Complete a tabela com tempos reais de execução:
O speedup é o tempo do teste com 1 worker dividido pelo tempo com 4 workers.

| Teste | 1 Worker | 2 Workers | 4 Workers | Speedup (4w) |
|-------|----------|-----------|-----------|--------------|
| Hash: 202cb962ac59075b964b07152d234b70<br>Charset: "0123456789"<br>Tamanho: 3<br>Senha: "123" | 0,009 s | 0,005 s | 0,003 s | 3,0 |
| Hash: 5d41402abc4b2a76b9719d911017c592<br>Charset: "abcdefghijklmnopqrstuvwxyz"<br>Tamanho: 5<br>Senha: "hello" | 2,98 s | 1,51 s | 0,82 s | 3,6 |

**O speedup foi linear? Por quê?**
Não, o speedup não foi linear. Apesar de dobrar o número de workers resultar em uma redução significativa no tempo de execução, a velocidade não dobrou exatamente. Isso ocorre devido ao overhead do sistema. A criação de processos com fork() e a substituição do código com execl() consomem tempo de CPU. Além disso, o sistema operacional precisa gerenciar a concorrência e a alternância entre os processos, o que adiciona uma pequena sobrecarga. Para a senha curta, o tempo de execução é tão pequeno que o overhead domina, e o speedup é mais modesto. Para a senha mais longa, a carga de trabalho é maior e o benefício da paralelização é mais evidente, mas as perdas por sincronização e competição por recursos impedem uma escala perfeitamente linear.
---

## 5. Desafios e Aprendizados
**Qual foi o maior desafio técnico que você enfrentou?**
Nosso maior desafio foi fazer a divisão de trabalho corretamente. Inicialmente, passávamos as senhas de início e fim da busca para cada worker, mas percebemos que a lógica estava incorreta e os processos estavam trabalhando em intervalos sobrepostos. Passamos um tempo significativo tentando depurar o problema. A solução foi mudar nossa abordagem: em vez de passar as senhas diretamente, o coordinator passou a calcular os índices numéricos que representam o início e o fim do pedaço de trabalho de cada worker. Depois, o próprio coordinator convertia esses índices em strings de senha usando a função index_to_password e as passava para o worker. Essa mudança garantiu que cada processo tivesse um intervalo de busca único e contínuo, finalmente fazendo a paralelização funcionar como deveria.
---

# Teste básico
./coordinator "900150983cd24fb0d6963f7d28e17f72" 3 "abc" 2

# Teste com senha maior
time ./coordinator "5d41402abc4b2a76b9719d911017c592" 5 "abcdefghijklmnopqrstuvwxyz" 4
```bash

**Checklist de Entrega:**
- [x] Código compila sem erros
- [x] Todos os TODOs foram implementados
- [x] Testes passam no `./tests/simple_test.sh`
- [x] Relatório preenchido
