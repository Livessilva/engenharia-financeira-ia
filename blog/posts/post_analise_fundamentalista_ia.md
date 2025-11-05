# 🤖💰 IA para Análise Fundamentalista: Automatizando a Leitura de Demonstrativos Financeiros

**Por Leonardo | Engenharia Financeira com IA** 🚀

A análise fundamentalista sempre foi considerada trabalhosa e demorada. Ler balanços patrimoniais, DREs e fluxos de caixa de dezenas de empresas consome horas preciosas do investidor. Mas e se você pudesse automatizar esse processo usando Inteligência Artificial e Python? 🐍✨ Hoje vou mostrar como transformar essa tarefa hercúlea em um sistema inteligente que analisa demonstrativos financeiros em segundos.

## ⚠️ O Problema: Análise Manual é Ineficiente

Imagine que você quer avaliar as 100 empresas do IBOVESPA. Manualmente, você precisaria:

- 📄 Acessar o site da CVM ou B3 para cada empresa
- ⬇️ Baixar os arquivos ITR e DFP
- 🔍 Extrair os dados relevantes de cada demonstrativo
- 📊 Calcular indicadores fundamentalistas
- 📈 Comparar com benchmarks do setor
- 📉 Identificar tendências históricas

Esse processo pode levar semanas. Com IA e automação, fazemos isso em minutos. ⚡

## 💡 A Solução: Pipeline Automatizado com Python e IA

Vou apresentar uma abordagem prática dividida em três camadas:

### 1️⃣ Extração Automatizada de Dados

Primeiro, precisamos coletar os dados. Existem algumas opções:

**Opção A: API da CVM** 🏛️
```python
import requests
import pandas as pd
from datetime import datetime
import zipfile
from io import BytesIO

def buscar_dados_cvm(cnpj_empresa, ano, trimestre):
    """
    Busca dados financeiros diretamente da CVM
    """
    url_base = "https://dados.cvm.gov.br/dados/CIA_ABERTA/DOC/ITR/DADOS/"
    
    # Monta URL do arquivo
    arquivo = f"itr_cia_aberta_{ano}.zip"
    url = url_base + arquivo
    
    # Download e extração
    response = requests.get(url)
    zip_file = zipfile.ZipFile(BytesIO(response.content))
    
    # Carrega DRE (Demonstração de Resultado)
    dre = pd.read_csv(
        zip_file.open(f'itr_cia_aberta_DRE_con_{ano}.csv'),
        sep=';',
        encoding='latin1'
    )
    
    # Filtra pela empresa
    dados_empresa = dre[dre['CNPJ_CIA'] == cnpj_empresa]
    
    return dados_empresa

# Exemplo de uso
cnpj_petrobras = '33.000.167/0001-01'
dados = buscar_dados_cvm(cnpj_petrobras, 2024, 3)
print(dados.head())
```

**Opção B: Biblioteca fundamentus** 📚
```python
import fundamentus
import pandas as pd

# Busca dados de todas as ações
dados = fundamentus.get_resultado()

# Filtra empresas com bons indicadores
empresas_boas = dados[
    (dados['roic'] > 0.15) &  # ROIC > 15%
    (dados['mrgliq'] > 0.10) &  # Margem líquida > 10%
    (dados['pl'] < 15) &  # P/L < 15
    (dados['divbpatr'] < 1)  # Dívida/Patrimônio < 1
]

print(empresas_boas.sort_values('roic', ascending=False))
```

### 2️⃣ Processamento com IA: Análise Inteligente

Agora vem a mágica da IA! Vamos usar modelos de linguagem para interpretar os dados:

```python
import anthropic
import json

def analisar_empresa_com_ia(dados_financeiros, ticker):
    """
    Usa Claude para análise fundamentalista profunda
    """
    client = anthropic.Anthropic(api_key="sua-chave-aqui")
    
    # Prepara contexto
    contexto = f"""
    Analise os seguintes dados financeiros da empresa {ticker}:
    
    Dados do Balanço:
    {json.dumps(dados_financeiros, indent=2)}
    
    Forneça:
    1. Análise de saúde financeira (0-10)
    2. Principais pontos fortes
    3. Principais riscos
    4. Recomendação (Comprar/Manter/Vender)
    5. Preço-alvo estimado
    """
    
    message = client.messages.create(
        model="claude-sonnet-4-5-20250929",
        max_tokens=2000,
        messages=[{"role": "user", "content": contexto}]
    )
    
    return message.content[0].text

# Exemplo de análise
analise = analisar_empresa_com_ia(dados, "PETR4")
print(analise)
```

### 3️⃣ Machine Learning para Identificar Padrões 🎯

Vamos além: criando um modelo que identifica empresas subavaliadas:

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import StandardScaler
import numpy as np

class DetectorEmpresasSubavaliadas:
    def __init__(self):
        self.modelo = RandomForestClassifier(n_estimators=100, random_state=42)
        self.scaler = StandardScaler()
        
    def preparar_features(self, df):
        """
        Extrai features relevantes dos dados financeiros
        """
        features = pd.DataFrame()
        
        # Indicadores de valor
        features['p_l'] = df['preco'] / df['lucro_por_acao']
        features['p_vp'] = df['preco'] / df['valor_patrimonial']
        features['ev_ebitda'] = df['enterprise_value'] / df['ebitda']
        
        # Indicadores de qualidade
        features['roe'] = df['lucro_liquido'] / df['patrimonio_liquido']
        features['roic'] = df['lucro_operacional'] / df['capital_investido']
        features['margem_liquida'] = df['lucro_liquido'] / df['receita']
        
        # Indicadores de crescimento
        features['crescimento_receita'] = df['receita'].pct_change(4)  # YoY
        features['crescimento_lucro'] = df['lucro_liquido'].pct_change(4)
        
        # Indicadores de solidez
        features['liquidez_corrente'] = df['ativo_circulante'] / df['passivo_circulante']
        features['divida_patrimonio'] = df['divida_total'] / df['patrimonio_liquido']
        
        return features
    
    def treinar(self, dados_historicos, labels):
        """
        Treina o modelo com dados históricos
        labels: 1 para empresas que tiveram bom desempenho, 0 caso contrário
        """
        X = self.preparar_features(dados_historicos)
        X_scaled = self.scaler.fit_transform(X)
        
        self.modelo.fit(X_scaled, labels)
        
        # Importância das features
        importancia = pd.DataFrame({
            'feature': X.columns,
            'importancia': self.modelo.feature_importances_
        }).sort_values('importancia', ascending=False)
        
        return importancia
    
    def prever(self, dados_empresa):
        """
        Prevê se a empresa está subavaliada
        """
        X = self.preparar_features(dados_empresa)
        X_scaled = self.scaler.transform(X)
        
        probabilidade = self.modelo.predict_proba(X_scaled)[:, 1]
        
        return {
            'subavaliada': probabilidade[0] > 0.7,
            'confianca': probabilidade[0],
            'features': X.iloc[0].to_dict()
        }

# Uso prático
detector = DetectorEmpresasSubavaliadas()

# Treinar com dados históricos (exemplo simplificado)
# dados_treino, labels_treino = carregar_dados_historicos()
# importancia = detector.treinar(dados_treino, labels_treino)

# Analisar empresa específica
resultado = detector.prever(dados_petr4)
print(f"Subavaliada: {resultado['subavaliada']}")
print(f"Confiança: {resultado['confianca']:.2%}")
```

## 🎨 Sistema Completo: Integrando Tudo

Agora vamos juntar tudo em um sistema automatizado:

```python
import schedule
import time
from datetime import datetime

class AnalisadorFundamentalistaIA:
    def __init__(self):
        self.detector = DetectorEmpresasSubavaliadas()
        self.historico_analises = []
        
    def analisar_mercado_completo(self):
        """
        Analisa todas as empresas da bolsa
        """
        print(f"🚀 Iniciando análise em {datetime.now()}")
        
        # 1. Buscar dados atualizados
        dados_mercado = fundamentus.get_resultado()
        
        # 2. Filtro inicial: liquidez mínima
        dados_filtrados = dados_mercado[dados_mercado['liquidezmediadiaria'] > 1000000]
        
        oportunidades = []
        
        for ticker in dados_filtrados.index:
            try:
                # 3. Análise quantitativa (ML)
                dados_empresa = dados_filtrados.loc[ticker]
                resultado_ml = self.detector.prever(dados_empresa)
                
                if resultado_ml['subavaliada']:
                    # 4. Análise qualitativa (IA)
                    analise_ia = analisar_empresa_com_ia(
                        dados_empresa.to_dict(), 
                        ticker
                    )
                    
                    oportunidades.append({
                        'ticker': ticker,
                        'confianca_ml': resultado_ml['confianca'],
                        'analise_ia': analise_ia,
                        'data': datetime.now()
                    })
                    
                    print(f"✅ Oportunidade encontrada: {ticker}")
                    
            except Exception as e:
                print(f"⚠️ Erro ao analisar {ticker}: {e}")
                continue
        
        # 5. Gera relatório
        self.gerar_relatorio(oportunidades)
        
        return oportunidades
    
    def gerar_relatorio(self, oportunidades):
        """
        Gera relatório em HTML
        """
        html = f"""
        <html>
        <head>
            <title>Relatório de Oportunidades - {datetime.now().strftime('%d/%m/%Y')}</title>
            <style>
                body {{ font-family: Arial; margin: 20px; }}
                .oportunidade {{ 
                    border: 1px solid #ddd; 
                    padding: 15px; 
                    margin: 10px 0;
                    border-radius: 5px;
                }}
                .ticker {{ font-size: 24px; font-weight: bold; color: #2c5aa0; }}
                .confianca {{ color: #27ae60; font-weight: bold; }}
            </style>
        </head>
        <body>
            <h1>🎯 Oportunidades Identificadas pela IA</h1>
            <p>Data: {datetime.now().strftime('%d/%m/%Y %H:%M')}</p>
            <p>Total de oportunidades: {len(oportunidades)}</p>
        """
        
        for op in sorted(oportunidades, key=lambda x: x['confianca_ml'], reverse=True):
            html += f"""
            <div class="oportunidade">
                <div class="ticker">{op['ticker']}</div>
                <div class="confianca">Confiança: {op['confianca_ml']:.1%}</div>
                <div style="margin-top: 10px;">
                    <strong>Análise da IA:</strong><br>
                    {op['analise_ia'].replace(chr(10), '<br>')}
                </div>
            </div>
            """
        
        html += "</body></html>"
        
        # Salva relatório
        with open(f"relatorio_{datetime.now().strftime('%Y%m%d')}.html", 'w') as f:
            f.write(html)
        
        print(f"📊 Relatório salvo!")
    
    def executar_rotina_diaria(self):
        """
        Agenda análise diária
        """
        # Executa após o fechamento do mercado
        schedule.every().day.at("18:30").do(self.analisar_mercado_completo)
        
        print("⏰ Rotina agendada para 18:30 diariamente")
        
        while True:
            schedule.run_pending()
            time.sleep(60)

# Inicializar sistema
analisador = AnalisadorFundamentalistaIA()

# Executar análise imediata
oportunidades = analisador.analisar_mercado_completo()

# Ou agendar para rodar automaticamente
# analisador.executar_rotina_diaria()
```

## 📊 Casos Reais de Uso

### Exemplo 1: Encontrando Empresas Small Caps Subavaliadas 💎

```python
def buscar_small_caps_baratas():
    """
    Estratégia específica para small caps
    """
    dados = fundamentus.get_resultado()
    
    # Filtros para small caps de qualidade
    criterios = (
        (dados['valormercado'] < 5_000_000_000) &  # Menos de 5 bilhões
        (dados['pl'] > 0) & (dados['pl'] < 10) &  # P/L entre 0 e 10
        (dados['roe'] > 0.15) &  # ROE > 15%
        (dados['divbpatr'] < 0.5) &  # Dívida controlada
        (dados['liquidezmediadiaria'] > 500_000)  # Liquidez mínima
    )
    
    small_caps = dados[criterios].copy()
    
    # Score personalizado
    small_caps['score'] = (
        (1 / small_caps['pl']) * 0.3 +  # Valor
        small_caps['roe'] * 0.3 +  # Rentabilidade
        small_caps['mrgliq'] * 0.2 +  # Margem
        (1 / (small_caps['divbpatr'] + 0.01)) * 0.2  # Solidez
    )
    
    return small_caps.sort_values('score', ascending=False).head(20)

top_small_caps = buscar_small_caps_baratas()
print(top_small_caps[['pl', 'roe', 'mrgliq', 'divbpatr', 'score']])
```

### Exemplo 2: Análise Setorial Comparativa 🏭

```python
def analisar_setor(setor_nome):
    """
    Compara empresas dentro do mesmo setor
    """
    # Dados de todas empresas
    dados = fundamentus.get_resultado()
    
    # Lista de empresas por setor (simplificado)
    setores = {
        'bancos': ['BBAS3', 'ITUB4', 'BBDC4', 'SANB11'],
        'varejo': ['MGLU3', 'AMER3', 'LREN3', 'BTOW3'],
        'energia': ['PETR4', 'ELET3', 'EQTL3', 'CPLE6']
    }
    
    empresas_setor = dados.loc[setores[setor_nome]]
    
    # Estatísticas do setor
    print(f"\n📈 Análise do Setor: {setor_nome.upper()}\n")
    print("="*50)
    
    metricas = ['pl', 'pvp', 'roe', 'roic', 'mrgliq']
    
    for metrica in metricas:
        media = empresas_setor[metrica].mean()
        melhor = empresas_setor[metrica].idxmax()
        
        print(f"\n{metrica.upper()}:")
        print(f"  Média do setor: {media:.2f}")
        print(f"  Melhor empresa: {melhor} ({empresas_setor.loc[melhor, metrica]:.2f})")
        print(f"\n  Ranking:")
        
        for ticker in empresas_setor.sort_values(metrica, ascending=False).index[:3]:
            valor = empresas_setor.loc[ticker, metrica]
            print(f"    {ticker}: {valor:.2f}")

# Analisar setor bancário
analisar_setor('bancos')
```

## 🚀 Próximos Passos e Melhorias

Este sistema pode ser expandido com:

1. **Análise de Sentimento de Notícias** 📰
   - Web scraping de portais financeiros
   - NLP para extrair sentimento sobre empresas
   - Integração com o score de ML

2. **Backtesting Automatizado** ⏮️
   - Testar estratégias em dados históricos
   - Calcular Sharpe Ratio e outros indicadores
   - Otimizar parâmetros

3. **Dashboard Interativo** 📱
   - Streamlit ou Dash para visualização
   - Gráficos interativos com Plotly
   - Alertas em tempo real

4. **Integração com Telegram/WhatsApp** 💬
   - Bot que envia alertas diários
   - Comandos para consultar análises
   - Notificações de oportunidades

## 💭 Conclusão

A combinação de engenharia de dados, machine learning e IA generativa revoluciona a análise fundamentalista. O que antes levava semanas agora leva minutos. O que era subjetivo agora é quantificável e replicável.

A grande vantagem competitiva não está mais em ter acesso aos dados (que são públicos), mas em processá-los de forma inteligente e veloz. E é exatamente isso que a IA nos permite fazer.

**Lembre-se:** ⚠️ Este sistema é uma ferramenta de apoio à decisão, não uma bola de cristal. Sempre faça sua própria análise e due diligence antes de investir. O mercado é imprevisível e nenhum modelo é 100% preciso.

---

## 📚 Recursos Adicionais

**Bibliotecas úteis:**
- `fundamentus` - Dados fundamentalistas brasileiros
- `yfinance` - Dados de preços e indicadores
- `pandas-datareader` - Múltiplas fontes de dados
- `sklearn` - Machine learning
- `anthropic` - API Claude para análise qualitativa

**APIs importantes:**
- CVM (Comissão de Valores Mobiliários)
- B3 (Bolsa brasileira)
- Alpha Vantage
- Financial Modeling Prep

**Próximo artigo:** Vou mostrar como criar um dashboard interativo para visualizar essas análises em tempo real! 🎯

---

**Gostou do conteúdo?** 
- 🔔 Inscreva-se no canal para mais conteúdo sobre IA aplicada a finanças
- 💬 Deixe nos comentários: qual empresa você gostaria de ver analisada pelo sistema?
- 🚀 Compartilhe com quem precisa automatizar suas análises!

**#EngenhariaFinanceira #InteligênciaArtificial #Python #AnáliseFundamentalista #InvestimentosInteligentes #IA #MachineLearning #MercadoFinanceiro**
