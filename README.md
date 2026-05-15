# 🖥️ Sistema de Gerenciamento de Chamados de TI

Projeto desenvolvido para a disciplina de **Estrutura de Dados I** do curso de Ciência da Computação no Instituto Federal Catarinense — Campus Concórdia, sob orientação do Prof. Bernardo Abreu.

---

## Sobre o projeto

Este sistema simula o gerenciamento de chamados de suporte técnico (helpdesk), permitindo o controle completo do ciclo de vida de cada chamado: abertura, acompanhamento, encerramento e histórico de operações.

A proposta une um contexto real e amplamente utilizado no mercado de TI — sistemas como Jira, ServiceNow e Zendesk operam com a mesma lógica central — com a aplicação prática dos conceitos estudados na disciplina, tornando o aprendizado das estruturas de dados mais tangível e direto.

---

## Funcionalidades

- Cadastro de chamados com código, título, descrição, técnico responsável e prioridade
- Remoção de chamados pelo código
- Busca por código ou por título
- Listagem de todos os chamados com status e prioridade
- Abertura e encerramento de chamados com controle de carga do técnico
- Histórico completo de operações realizadas no sistema

---

## Estruturas de dados utilizadas

**Lista encadeada** — armazena o catálogo de chamados cadastrados, permitindo inserção, remoção e busca de forma dinâmica.

**Pilha** — registra o histórico de todas as operações realizadas: chamados abertos, encerrados, removidos e cadastrados, funcionando como um log de auditoria do sistema.

---

## Organização do código

O projeto é modularizado em arquivos `.c` e `.h`, separando as responsabilidades:

```
├── main.c        # Ponto de entrada e menu interativo
├── chamado.h/c   # Definição da struct Chamado
├── lista.h/c     # Implementação da lista encadeada
└── pilha.h/c     # Implementação da pilha
```

---

## Disciplina

> Estrutura de Dados I — Ciência da Computação  
> Instituto Federal Catarinense, Campus Concórdia  
> Prof. Bernardo Abreu
