Full Stack Developer · Mobile & Web

# Deijaí Miranda *Almeida*

Construo apps com Angular, Ionic, React, Flutter, Node e Java. Também desenvolvo com IA aplicada: agentes, RAG e MCP. Estudando Go.

[GitHub @Deijai](https://github.com/Deijai) [LinkedIn](https://www.linkedin.com/in/deija%C3%AD-miranda-almeida-345784108/) [Blog divklass](https://divklass.com.br/)

agent.go

```
type Agent struct {
    Model string
    Tools []Tool
}

func (a *Agent) Run(goal string) string {
    msgs := []Msg{{"user", goal}}
    for {
        reply := a.Think(msgs)   // LLM
        if reply.Done { return reply.Text }
        out := a.Call(reply.Tool) // ação
        msgs = append(msgs, out)  // observa
    }
}
```

## Stack

O que uso no dia a dia, do front ao banco de dados.

### Front-end & Mobile

AngularReactIonicFlutterTypeScriptJavaScriptHTMLCSSSassBootstrapRedux

### Back-end & Dados

Node.jsExpressNestJSJavaSpringPHPGraphQLMongoDBPostgreSQLFirebase

### DevOps & Testes

GitDockerNginxLinuxAzureWebpackJasmineKarma

## IA aplicada

Agentes de IA que fazem trabalho de verdade, com LLMs, RAG e ferramentas conectadas.

**1 · OBJETIVO**O usuário pede uma tarefa.

**2 · LLM**O modelo decide o próximo passo.

**3 · TOOL / MCP**Chama API, banco ou arquivo.

**4 · OBSERVA**Lê o resultado e volta ao passo 2.

// o loop de um agente de IA, o mesmo que está no agent.go acima

Agentes de IALLMsRAGEmbeddingsMCPTool usePrompt & context engineeringAvaliação de LLMsIA em produçãoGo (estudando)

## Vamos conversar

Pergunte sobre Stack JS (React, Angular, Ionic, Node) ou venha colaborar em Open Source.

[GitHubgithub.com/Deijai](https://github.com/Deijai) [LinkedInDeijaí Miranda Almeida](https://www.linkedin.com/in/deija%C3%AD-miranda-almeida-345784108/) [Instagram@deijai.ma](https://instagram.com/deijai.ma) [Facebookdjair.miranda](https://www.facebook.com/djair.miranda) [Artigosdivklass.com.br](https://divklass.com.br/)

E-mail: `djairn18@gmail.com`

© Deijaí Miranda Almeida · feito com carinho e um loop de agente
