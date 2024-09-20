# CrazyAssistant Chatbot Documentation

Aqui você encontrará detalhes aprofundados sobre a instalação, configuração, funcionalidades e o funcionamento interno do projeto.

## 📚 Índice
- [Introdução](#introdução)
- [Arquitetura do Projeto](#arquitetura-do-projeto)
- [Instalação e Configuração](#instalação-e-configuração)
- [Fluxo de Funcionamento](#fluxo-de-funcionamento)
- [Customização da Aplicação](#customização-da-aplicação)
- [Fontes](#fontes)

---

## Introdução

O **CrazyAssistant** é um chatbot avançado que combina **RAG (Retrieval-Augmented Generation)** e **LLaMA** para interações dinâmicas e baseadas em documentos. Seu objetivo é oferecer uma experiência inteligente para responder a perguntas com base em documentos locais, nuvens como **SharePoint**, e descrever imagens automaticamente.

---

## Arquitetura do Projeto

A arquitetura do **CrazyAssistant** se baseia na integração entre diferentes tecnologias para fornecer um chatbot robusto. O projeto utiliza:

- **LLaMA**: LLM para o processamento de linguagem natural e geração de respostas.
- **RAG (Retrieval-Augmented Generation)**: Combina recuperação de informações e geração de respostas para fornecer interações baseadas em contexto.
- **BLIP**: Utilizado para gerar descrições de imagens carregadas pelo usuário.
- **Pytesseract**: Para realizar OCR em imagens.
- **Persistência de Conversas**: Todas as interações são armazenadas para permitir continuidade em futuras sessões.
- **Ollama**: Ferramenta que facilita o uso de Modelos de Linguagem de Grande Escala (LLMs).
- **LlamaIndex**: Framework para Aplicações de LLM com Contexto Aumentado. O LlamaIndex não impõe restrições sobre como você usa os LLMs. Você pode usar LLMs como auto-completar, chatbots, agentes e muito mais. 

### Diagrama de Fluxo:

:::mermaid
sequenceDiagram
    participant main.py
    participant config.json
    participant SharePointReader
    participant display_documents
    participant manage_index
    participant configure_chat_memory
    participant setup_chat_engine
    participant chat_loop

    main.py->>config.json: Carrega configuração
    main.py->>SharePointReader: Inicializa SharePointReader com config.json
    SharePointReader->>main.py: Retorna documentos processados
    main.py->>display_documents: Exibe documentos no terminal
    main.py->>manage_index: Gerencia o índice com os documentos
    manage_index->>main.py: Retorna índice (index.pkl)
    main.py->>configure_chat_memory: Configura a memória do chat com o nome do usuário
    configure_chat_memory->>main.py: Retorna memória configurada
    main.py->>setup_chat_engine: Configura o motor de chat com o índice e memória
    setup_chat_engine->>main.py: Retorna motor de chat configurado
    main.py->>chat_loop: Inicia o loop de interação do chat
    chat_loop->>main.py: Processa interações no chat
:::
---

## Instalação e Configuração

### Requisitos

Antes de iniciar, certifique-se de que você tem os seguintes componentes instalados:
- **Miniconda** ou **Anaconda**
- **Tesseract OCR**
- **NVIDIA Drivers** (para suporte a CUDA)
- **Ollama** (para LLM)

### Passos de Instalação

1. Clone o repositório
2. Instale as dependências e crie o ambiente Python:
   ```bash
   conda create --name llama python=3.9
   conda activate llama
   pip install -r requirements.txt
   ```

3. Configure o Tesseract OCR e instale os drivers da NVIDIA conforme descrito no [README]().

4. Instale o **Ollama** e faça o pull do modelo de LLM desejado.

** Para Mais informações de instalação acesse o [README]() do projeto.

*** Certifique-se de instalar a versão correta do **PyTorch** compatível com os drivers de GPU da sua máquina. Mais detalhes estão disponíveis no site oficial do [PyTorch](https://pytorch.org/get-started/locally/).

---

## Fluxo de Funcionamento

### Interações Baseadas em Documentos locais

1. Carregue arquivos que deseja usar na pasta `/data`.
2. Crie um arquivo ``config.json`` na root do projeto, seu formato deve ser o seguinte:
```json
{
    "tesseract_cmd": "C:/Users/<seu-user>/AppData/Local/Programs/Tesseract-OCR/tesseract.exe",
}
``` 
adicione o caminho do tesseract.exe instalado.

3. No terminal rode a main (``python main.py``).
4. O terminal vai te perguntar o seu nome, é esse nome que será usado para salvar as conversas como contexto pro chat na pasta ``/chat-memory``. Caso você use o mesmo nome (não importa maiúsculo e minúsculo) ele terá a memória das suas últimas conversas.
5. O chatbot irá analisar os documentos e permitirá que você faça perguntas baseadas neles.

### Interações Baseadas em Documentos no SharePoint

1. Crie um registro de App no Azure ([Step 3: Create a Microsoft Entra application registration](https://learn.microsoft.com/en-us/azure/search/search-howto-index-sharepoint-online#step-3-create-a-microsoft-entra-application-registration)).
2. Use as seguintes [API Permissions](https://llamahub.ai/l/readers/llama-index-readers-microsoft-sharepoint?from=all).
3. Crie o arquivo config.json com as informações do Azure e do site SharePoint e pasta que deseja acessar os documentos. O formato deve ser:
```json
{
    "tesseract_cmd": "C:/Users/<seu-user>/AppData/Local/Programs/Tesseract-OCR/tesseract.exe",
    "client_id": "<ID do aplicativo (cliente)>",
    "client_secret": "<Segredo do seu App register>",
    "tenant_id": "<ID do diretório (locatário)>",
    "sharepoint_site_name": "Sample Site",
    "sharepoint_folder_path": "Test"
}
``` 
Informações do SharePoint:
<IMG  src="https://github.com/run-llama/llama_index/blob/main/llama-index-integrations/readers/llama-index-readers-microsoft-sharepoint/llama_index/readers/microsoft_sharepoint/file_path_info.png?raw=true"  alt="file_path_info.png"/>

4. No terminal rode a main (``python main.py``).
5. O terminal vai te perguntar o seu nome, é esse nome que será usado para salvar as conversas como contexto pro chat na pasta ``/chat-memory``. Caso você use o mesmo nome (não importa maiúsculo e minúsculo) ele terá a memória das suas últimas conversas.
6. O chatbot irá analisar os documentos e permitirá que você faça perguntas baseadas neles.

---

## Customização da Aplicação
### Persistência do index

O index pode ser salvo e carregado de duas formas, através do pickle (será salvo na pasta ``/pickle``) e da persistência simples do llama index (será salvo na pasta ``/persist-content``), isso pode ser alterado no arquivo ``tools/index_management.py`` e o nome do index salvo para o caso do index pode ser alterado na main na seguinte linha de código:
```python
index_pickle = manage_index(documents, index_path="index/index.pkl") 
```
** Também é possível persistir o index com o uso banco de dados ChromaDB, mais informações [aqui](https://docs.llamaindex.ai/en/stable/understanding/storing/storing/).

### Chat

- Todas as conversas são armazenadas na pasta `chat-memory/` e podem ser utilizadas para consultas futuras, permitindo que o chatbot continue o contexto de interações anteriores.
- O contexto do chat pode ser alterado para melhor atender as tarefas atribuídas pelo chat, atributos dinâmicos também podem ser adicionados. Altera-se o contexto no arquivo ``/tools/chat_helpers.py``, no parâmetro ``context_prompt`` dentro de:
```python
chat_engine = index_pickle.as_chat_engine(
        chat_mode="condense_plus_context",
        memory=memory,
            context_prompt = (
            f"You are a chatbot called CrazyAssistant, that speaks im portuguese-BR, able to have normal interactions, as well as help"
            f" employees with their questions about the documents of the CrazyTechLabs Company. "
            f"Your current user is {user_name}. Here are the relevant documents for the context:\n"
            "{context_str}"
            "\nInstruction: Use the previous chat history, or the context above, to interact and help the user."
            " If the user asks something outside the scope of the CrazyTechLabs documents, just say you don't know."
            " If the user asks you to list the documents, list all of them."
        ),
        verbose=False,
        max_results=100,
        top_k=100,
        similarity_top_k=10,
        streaming=True
    )
```

### Modificar a LLM e Embed Model
Utilize diferentes modelos disponíveis no **Ollama** ou adapte para outros serviços de LLM, isso pode ser alterado na main em:
```python
def configure_models():
    """Configura os modelos de embedding e LLM."""
    Settings.embed_model = HuggingFaceEmbedding(model_name="sentence-transformers/all-mpnet-base-v2", device="cuda")
    Settings.llm = Ollama(model="gemma2:27b", temperature=0, request_timeout=500.0, device="cuda")
```
---

## Fontes:
- [GitHub Ollama](https://github.com/ollama/ollama)
- [Site Ollama -> modelos disponíveis aqui](https://ollama.com/)
- [Site LlamaIndex](https://docs.llamaindex.ai/en/stable/)
- [Tesseract](https://github.com/tesseract-ocr/tesseract)
- [Pytorch](https://pytorch.org/get-started/locally/)
- [How to setup NVIDIA GPU for PyTorch on Windows 10/11](https://www.youtube.com/watch?v=r7Am-ZGMef8)



