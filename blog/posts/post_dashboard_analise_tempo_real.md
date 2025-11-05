# 📊🤖 Dashboard Interativo com IA: Visualize Suas Análises Financeiras em Tempo Real

**Por Leonardo | Engenharia Financeira com IA** 🚀

No último artigo, mostrei como automatizar a análise fundamentalista usando Python e IA. Mas vamos ser honestos: ver dados em um terminal preto e branco é entediante e pouco prático. 😴

Hoje vou te ensinar a criar um **dashboard profissional e interativo** que atualiza em tempo real, exibe gráficos bonitos, e pode ser acessado de qualquer dispositivo - inclusive seu celular! 📱💻

E a melhor parte? Você vai fazer tudo isso com **Python gratuito**, sem precisar pagar por plataformas caras ou saber JavaScript. Vamos usar **Streamlit** e **Plotly** para criar uma interface que até analistas profissionais de Wall Street vão invejar! 💪

## 🎯 O Que Vamos Construir

Vou te mostrar como criar um sistema completo com:

✅ **Dashboard principal** com indicadores em tempo real  
✅ **Gráficos interativos** de candlestick, volume e indicadores técnicos  
✅ **Análise fundamentalista** com comparação setorial  
✅ **Alertas inteligentes** usando IA  
✅ **Watchlist personalizada** com suas ações favoritas  
✅ **Backtesting visual** de estratégias  
✅ **Relatórios em PDF** automatizados  

## 🛠️ Setup Inicial: Instalando as Ferramentas

Primeiro, vamos instalar as bibliotecas necessárias:

```bash
pip install streamlit plotly pandas yfinance fundamentus anthropic --break-system-packages
pip install plotly-express numpy ta-lib --break-system-packages
```

### Estrutura do Projeto 📁

```
dashboard_financeiro/
│
├── app.py                    # Aplicação principal
├── pages/
│   ├── 1_📈_Análise_Técnica.py
│   ├── 2_📊_Fundamentalista.py
│   ├── 3_🤖_IA_Insights.py
│   └── 4_📋_Relatórios.py
├── utils/
│   ├── dados.py             # Funções de coleta de dados
│   ├── indicadores.py       # Cálculo de indicadores
│   └── ia_analise.py        # Integração com IA
└── config.py                # Configurações
```

## 📱 Dashboard Principal: Home com Visão Geral

Vamos começar criando o arquivo principal `app.py`:

```python
import streamlit as st
import plotly.graph_objects as go
import plotly.express as px
import pandas as pd
import yfinance as yf
from datetime import datetime, timedelta
import fundamentus

# Configuração da página
st.set_page_config(
    page_title="Dashboard Financeiro IA",
    page_icon="📊",
    layout="wide",
    initial_sidebar_state="expanded"
)

# CSS customizado para deixar bonito
st.markdown("""
    <style>
    .main {
        background-color: #0e1117;
    }
    .stMetric {
        background-color: #1e2130;
        padding: 15px;
        border-radius: 10px;
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
    }
    .big-font {
        font-size: 50px !important;
        font-weight: bold;
        color: #00ff88;
    }
    </style>
    """, unsafe_allow_html=True)

def main():
    # Header
    col1, col2, col3 = st.columns([1, 2, 1])
    
    with col2:
        st.markdown("<h1 style='text-align: center; color: #00ff88;'>📊 Dashboard Financeiro com IA</h1>", 
                    unsafe_allow_html=True)
        st.markdown("<p style='text-align: center; color: #888;'>Engenharia Financeira | Análise em Tempo Real</p>", 
                    unsafe_allow_html=True)
    
    # Sidebar com configurações
    with st.sidebar:
        st.image("https://via.placeholder.com/150x50/1e2130/00ff88?text=IA+Finance", 
                 use_container_width=True)
        st.markdown("---")
        
        # Watchlist
        st.subheader("📋 Watchlist")
        watchlist = st.multiselect(
            "Selecione ativos:",
            ["PETR4.SA", "VALE3.SA", "ITUB4.SA", "BBDC4.SA", "MGLU3.SA", 
             "WEGE3.SA", "RENT3.SA", "B3SA3.SA"],
            default=["PETR4.SA", "VALE3.SA", "ITUB4.SA"]
        )
        
        # Período de análise
        st.markdown("---")
        st.subheader("⏰ Período")
        periodo = st.selectbox(
            "Selecione:",
            ["1 Dia", "5 Dias", "1 Mês", "3 Meses", "6 Meses", "1 Ano", "5 Anos"],
            index=3
        )
        
        # Atualização automática
        st.markdown("---")
        auto_refresh = st.checkbox("🔄 Atualização Automática", value=True)
        if auto_refresh:
            refresh_interval = st.slider("Intervalo (segundos):", 10, 300, 60)
    
    # Métricas principais
    st.markdown("### 📊 Visão Geral do Mercado")
    
    col1, col2, col3, col4, col5 = st.columns(5)
    
    # IBOVESPA
    ibov = yf.Ticker("^BVSP")
    ibov_data = ibov.history(period="2d")
    ibov_atual = ibov_data['Close'].iloc[-1]
    ibov_anterior = ibov_data['Close'].iloc[-2]
    ibov_var = ((ibov_atual - ibov_anterior) / ibov_anterior) * 100
    
    with col1:
        st.metric(
            label="📈 IBOVESPA",
            value=f"{ibov_atual:,.0f}",
            delta=f"{ibov_var:.2f}%"
        )
    
    # S&P 500
    sp500 = yf.Ticker("^GSPC")
    sp500_data = sp500.history(period="2d")
    sp500_atual = sp500_data['Close'].iloc[-1]
    sp500_anterior = sp500_data['Close'].iloc[-2]
    sp500_var = ((sp500_atual - sp500_anterior) / sp500_anterior) * 100
    
    with col2:
        st.metric(
            label="🇺🇸 S&P 500",
            value=f"{sp500_atual:,.2f}",
            delta=f"{sp500_var:.2f}%"
        )
    
    # Bitcoin
    btc = yf.Ticker("BTC-USD")
    btc_data = btc.history(period="2d")
    btc_atual = btc_data['Close'].iloc[-1]
    btc_anterior = btc_data['Close'].iloc[-2]
    btc_var = ((btc_atual - btc_anterior) / btc_anterior) * 100
    
    with col3:
        st.metric(
            label="₿ Bitcoin",
            value=f"${btc_atual:,.0f}",
            delta=f"{btc_var:.2f}%"
        )
    
    # Dólar
    dolar = yf.Ticker("USDBRL=X")
    dolar_data = dolar.history(period="2d")
    dolar_atual = dolar_data['Close'].iloc[-1]
    dolar_anterior = dolar_data['Close'].iloc[-2]
    dolar_var = ((dolar_atual - dolar_anterior) / dolar_anterior) * 100
    
    with col4:
        st.metric(
            label="💵 Dólar",
            value=f"R$ {dolar_atual:.2f}",
            delta=f"{dolar_var:.2f}%"
        )
    
    # Euro
    euro = yf.Ticker("EURBRL=X")
    euro_data = euro.history(period="2d")
    euro_atual = euro_data['Close'].iloc[-1]
    euro_anterior = euro_data['Close'].iloc[-2]
    euro_var = ((euro_atual - euro_anterior) / euro_anterior) * 100
    
    with col5:
        st.metric(
            label="💶 Euro",
            value=f"R$ {euro_atual:.2f}",
            delta=f"{euro_var:.2f}%"
        )
    
    st.markdown("---")
    
    # Gráficos da Watchlist
    st.markdown("### 🎯 Suas Ações (Watchlist)")
    
    if watchlist:
        # Criar abas para cada ativo
        tabs = st.tabs([ticker.replace(".SA", "") for ticker in watchlist])
        
        for i, ticker in enumerate(watchlist):
            with tabs[i]:
                mostrar_grafico_ativo(ticker, periodo)
    else:
        st.info("👆 Selecione alguns ativos na barra lateral para começar!")
    
    # Heatmap de Performance
    st.markdown("---")
    st.markdown("### 🔥 Heatmap de Performance")
    
    col1, col2 = st.columns([2, 1])
    
    with col1:
        criar_heatmap_performance(watchlist)
    
    with col2:
        mostrar_top_gainers_losers()
    
    # Auto-refresh
    if auto_refresh:
        import time
        time.sleep(refresh_interval)
        st.rerun()

def mostrar_grafico_ativo(ticker, periodo):
    """
    Cria gráfico de candlestick interativo para um ativo
    """
    # Mapear período
    periodo_map = {
        "1 Dia": "1d",
        "5 Dias": "5d",
        "1 Mês": "1mo",
        "3 Meses": "3mo",
        "6 Meses": "6mo",
        "1 Ano": "1y",
        "5 Anos": "5y"
    }
    
    # Buscar dados
    ativo = yf.Ticker(ticker)
    df = ativo.history(period=periodo_map[periodo])
    
    if df.empty:
        st.error(f"Não foi possível carregar dados para {ticker}")
        return
    
    # Informações do ativo
    info = ativo.info
    
    col1, col2, col3, col4 = st.columns(4)
    
    with col1:
        preco_atual = df['Close'].iloc[-1]
        st.metric("💰 Preço Atual", f"R$ {preco_atual:.2f}")
    
    with col2:
        var_periodo = ((df['Close'].iloc[-1] - df['Close'].iloc[0]) / df['Close'].iloc[0]) * 100
        st.metric("📊 Variação", f"{var_periodo:.2f}%")
    
    with col3:
        volume_medio = df['Volume'].mean()
        st.metric("📈 Volume Médio", f"{volume_medio/1000000:.1f}M")
    
    with col4:
        volatilidade = df['Close'].pct_change().std() * 100
        st.metric("⚡ Volatilidade", f"{volatilidade:.2f}%")
    
    # Gráfico de Candlestick
    fig = go.Figure()
    
    fig.add_trace(go.Candlestick(
        x=df.index,
        open=df['Open'],
        high=df['High'],
        low=df['Low'],
        close=df['Close'],
        name='Preço',
        increasing_line_color='#00ff88',
        decreasing_line_color='#ff0051'
    ))
    
    # Adicionar médias móveis
    df['MA20'] = df['Close'].rolling(window=20).mean()
    df['MA50'] = df['Close'].rolling(window=50).mean()
    
    fig.add_trace(go.Scatter(
        x=df.index,
        y=df['MA20'],
        name='MA 20',
        line=dict(color='orange', width=1)
    ))
    
    fig.add_trace(go.Scatter(
        x=df.index,
        y=df['MA50'],
        name='MA 50',
        line=dict(color='blue', width=1)
    ))
    
    fig.update_layout(
        title=f"{ticker.replace('.SA', '')} - Análise Técnica",
        yaxis_title="Preço (R$)",
        xaxis_title="Data",
        template="plotly_dark",
        height=500,
        hovermode='x unified',
        xaxis_rangeslider_visible=False
    )
    
    st.plotly_chart(fig, use_container_width=True)
    
    # Volume
    fig_volume = go.Figure()
    
    colors = ['#00ff88' if df['Close'].iloc[i] > df['Open'].iloc[i] else '#ff0051' 
              for i in range(len(df))]
    
    fig_volume.add_trace(go.Bar(
        x=df.index,
        y=df['Volume'],
        marker_color=colors,
        name='Volume'
    ))
    
    fig_volume.update_layout(
        title="Volume",
        yaxis_title="Volume",
        template="plotly_dark",
        height=200,
        showlegend=False
    )
    
    st.plotly_chart(fig_volume, use_container_width=True)

def criar_heatmap_performance(watchlist):
    """
    Cria heatmap de performance dos ativos
    """
    if not watchlist:
        st.info("Adicione ativos à watchlist para ver o heatmap")
        return
    
    # Coletar dados de performance
    dados_performance = []
    
    for ticker in watchlist:
        ativo = yf.Ticker(ticker)
        hist = ativo.history(period="1y")
        
        if not hist.empty:
            # Calcular retornos
            ret_1d = ((hist['Close'].iloc[-1] - hist['Close'].iloc[-2]) / hist['Close'].iloc[-2]) * 100
            ret_1w = ((hist['Close'].iloc[-1] - hist['Close'].iloc[-5]) / hist['Close'].iloc[-5]) * 100
            ret_1m = ((hist['Close'].iloc[-1] - hist['Close'].iloc[-21]) / hist['Close'].iloc[-21]) * 100
            ret_3m = ((hist['Close'].iloc[-1] - hist['Close'].iloc[-63]) / hist['Close'].iloc[-63]) * 100
            ret_1y = ((hist['Close'].iloc[-1] - hist['Close'].iloc[0]) / hist['Close'].iloc[0]) * 100
            
            dados_performance.append({
                'Ativo': ticker.replace('.SA', ''),
                '1D': ret_1d,
                '1S': ret_1w,
                '1M': ret_1m,
                '3M': ret_3m,
                '1A': ret_1y
            })
    
    df_perf = pd.DataFrame(dados_performance)
    df_perf = df_perf.set_index('Ativo')
    
    # Criar heatmap
    fig = go.Figure(data=go.Heatmap(
        z=df_perf.values,
        x=df_perf.columns,
        y=df_perf.index,
        colorscale=[
            [0, '#ff0051'],      # Vermelho para negativo
            [0.5, '#1e2130'],    # Cinza para neutro
            [1, '#00ff88']       # Verde para positivo
        ],
        zmid=0,
        text=df_perf.values,
        texttemplate='%{text:.1f}%',
        textfont={"size": 12},
        colorbar=dict(title="Retorno %")
    ))
    
    fig.update_layout(
        title="Performance por Período",
        template="plotly_dark",
        height=300,
        xaxis_title="Período",
        yaxis_title="Ativo"
    )
    
    st.plotly_chart(fig, use_container_width=True)

def mostrar_top_gainers_losers():
    """
    Mostra maiores altas e baixas do dia
    """
    st.markdown("#### 🚀 Top Gainers")
    
    # Buscar dados do IBOVESPA
    try:
        dados = fundamentus.get_resultado()
        dados['var_dia'] = dados['dia'].str.rstrip('%').astype('float')
        
        # Top 5 maiores altas
        top_gainers = dados.nlargest(5, 'var_dia')[['var_dia', 'pl', 'roe']]
        
        for ticker, row in top_gainers.iterrows():
            col1, col2 = st.columns([3, 1])
            with col1:
                st.write(f"**{ticker}**")
            with col2:
                st.write(f"🟢 +{row['var_dia']:.2f}%")
        
        st.markdown("#### 📉 Top Losers")
        
        # Top 5 maiores quedas
        top_losers = dados.nsmallest(5, 'var_dia')[['var_dia', 'pl', 'roe']]
        
        for ticker, row in top_losers.iterrows():
            col1, col2 = st.columns([3, 1])
            with col1:
                st.write(f"**{ticker}**")
            with col2:
                st.write(f"🔴 {row['var_dia']:.2f}%")
                
    except Exception as e:
        st.warning(f"Erro ao carregar top gainers/losers: {e}")

if __name__ == "__main__":
    main()
```

## 📊 Página 2: Análise Fundamentalista

Agora vamos criar `pages/2_📊_Fundamentalista.py`:

```python
import streamlit as st
import plotly.graph_objects as go
import plotly.express as px
import pandas as pd
import fundamentus
import yfinance as yf

st.set_page_config(page_title="Análise Fundamentalista", page_icon="📊", layout="wide")

st.title("📊 Análise Fundamentalista")
st.markdown("---")

# Sidebar
with st.sidebar:
    st.subheader("🔍 Filtros")
    
    # Filtros de valuation
    pl_max = st.slider("P/L Máximo:", 0, 50, 15)
    pvp_max = st.slider("P/VP Máximo:", 0.0, 5.0, 2.0, 0.1)
    roe_min = st.slider("ROE Mínimo (%):", 0, 50, 10)
    div_yield_min = st.slider("Dividend Yield Mínimo (%):", 0.0, 15.0, 3.0, 0.5)
    
    st.markdown("---")
    setor = st.selectbox(
        "Setor:",
        ["Todos", "Bancos", "Energia", "Varejo", "Siderurgia", "Tecnologia"]
    )

# Carregar dados
@st.cache_data(ttl=3600)
def carregar_dados_fundamentalistas():
    """Cache de 1 hora para dados fundamentalistas"""
    return fundamentus.get_resultado()

with st.spinner("🔄 Carregando dados fundamentalistas..."):
    dados = carregar_dados_fundamentalistas()

# Aplicar filtros
dados_filtrados = dados[
    (dados['pl'] > 0) & (dados['pl'] < pl_max) &
    (dados['pvp'] > 0) & (dados['pvp'] < pvp_max) &
    (dados['roe'] > roe_min / 100) &
    (dados['dy'] > div_yield_min / 100)
]

st.success(f"✅ {len(dados_filtrados)} empresas encontradas com os filtros aplicados")

# Tabs
tab1, tab2, tab3, tab4 = st.tabs(["📈 Ranking", "🔍 Comparação", "📊 Setorial", "💎 Valuation"])

with tab1:
    st.markdown("### 🏆 Ranking de Empresas")
    
    # Criar score composto
    dados_filtrados['score'] = (
        (1 / dados_filtrados['pl']) * 0.25 +
        (1 / dados_filtrados['pvp']) * 0.20 +
        dados_filtrados['roe'] * 0.25 +
        dados_filtrados['roic'] * 0.15 +
        dados_filtrados['dy'] * 0.15
    )
    
    top_20 = dados_filtrados.nlargest(20, 'score')[
        ['cotacao', 'pl', 'pvp', 'roe', 'roic', 'dy', 'mrgliq', 'score']
    ]
    
    # Formatar para exibição
    top_20_display = top_20.copy()
    top_20_display['roe'] = (top_20_display['roe'] * 100).round(2).astype(str) + '%'
    top_20_display['roic'] = (top_20_display['roic'] * 100).round(2).astype(str) + '%'
    top_20_display['dy'] = (top_20_display['dy'] * 100).round(2).astype(str) + '%'
    top_20_display['mrgliq'] = (top_20_display['mrgliq'] * 100).round(2).astype(str) + '%'
    top_20_display['score'] = top_20_display['score'].round(3)
    
    st.dataframe(
        top_20_display,
        use_container_width=True,
        height=600
    )
    
    # Gráfico de radar do top 3
    st.markdown("### 🎯 Comparação Top 3")
    
    top_3 = dados_filtrados.nlargest(3, 'score')
    
    fig = go.Figure()
    
    categorias = ['P/L', 'P/VP', 'ROE', 'ROIC', 'DY', 'Margem Líq']
    
    for ticker in top_3.index:
        valores = [
            1 / top_3.loc[ticker, 'pl'],  # Inverso do P/L (menor é melhor)
            1 / top_3.loc[ticker, 'pvp'],  # Inverso do P/VP
            top_3.loc[ticker, 'roe'],
            top_3.loc[ticker, 'roic'],
            top_3.loc[ticker, 'dy'],
            top_3.loc[ticker, 'mrgliq']
        ]
        
        # Normalizar valores (0-1)
        valores_norm = [(v - min(valores)) / (max(valores) - min(valores) + 0.001) 
                        for v in valores]
        
        fig.add_trace(go.Scatterpolar(
            r=valores_norm,
            theta=categorias,
            fill='toself',
            name=ticker
        ))
    
    fig.update_layout(
        polar=dict(radialaxis=dict(visible=True, range=[0, 1])),
        template="plotly_dark",
        height=500,
        title="Análise Multidimensional - Top 3"
    )
    
    st.plotly_chart(fig, use_container_width=True)

with tab2:
    st.markdown("### 🔍 Comparação Detalhada")
    
    col1, col2 = st.columns(2)
    
    with col1:
        ticker1 = st.selectbox("Empresa 1:", dados_filtrados.index, key="ticker1")
    
    with col2:
        ticker2 = st.selectbox("Empresa 2:", dados_filtrados.index, 
                               index=min(1, len(dados_filtrados)-1), key="ticker2")
    
    if ticker1 and ticker2:
        comparar_empresas(ticker1, ticker2, dados_filtrados)

with tab3:
    st.markdown("### 📊 Análise Setorial")
    
    # Mapa de setores (simplificado)
    setores_map = {
        'PETR4': 'Energia',
        'VALE3': 'Mineração',
        'ITUB4': 'Bancos',
        'BBDC4': 'Bancos',
        'MGLU3': 'Varejo',
        'WEGE3': 'Indústria',
        'RENT3': 'Varejo',
        # Adicionar mais conforme necessário
    }
    
    # Adicionar coluna de setor
    dados_com_setor = dados_filtrados.copy()
    dados_com_setor['setor'] = dados_com_setor.index.map(
        lambda x: setores_map.get(x, 'Outros')
    )
    
    # Médias por setor
    medias_setor = dados_com_setor.groupby('setor').agg({
        'pl': 'mean',
        'pvp': 'mean',
        'roe': 'mean',
        'dy': 'mean'
    }).round(2)
    
    col1, col2 = st.columns(2)
    
    with col1:
        # Gráfico de P/L por setor
        fig_pl = px.bar(
            medias_setor,
            y=medias_setor.index,
            x='pl',
            orientation='h',
            title="P/L Médio por Setor",
            labels={'pl': 'P/L', 'setor': 'Setor'},
            color='pl',
            color_continuous_scale='RdYlGn_r'
        )
        fig_pl.update_layout(template="plotly_dark", height=400)
        st.plotly_chart(fig_pl, use_container_width=True)
    
    with col2:
        # Gráfico de ROE por setor
        fig_roe = px.bar(
            medias_setor,
            y=medias_setor.index,
            x='roe',
            orientation='h',
            title="ROE Médio por Setor",
            labels={'roe': 'ROE', 'setor': 'Setor'},
            color='roe',
            color_continuous_scale='RdYlGn'
        )
        fig_roe.update_layout(template="plotly_dark", height=400)
        st.plotly_chart(fig_roe, use_container_width=True)

with tab4:
    st.markdown("### 💎 Análise de Valuation")
    
    # Scatter plot P/L vs ROE
    fig_scatter = px.scatter(
        dados_filtrados,
        x='pl',
        y='roe',
        size='valormercado',
        color='dy',
        hover_name=dados_filtrados.index,
        labels={'pl': 'P/L', 'roe': 'ROE', 'dy': 'Dividend Yield'},
        title="Valuation: P/L vs ROE (tamanho = valor de mercado)",
        color_continuous_scale='RdYlGn'
    )
    
    fig_scatter.update_layout(
        template="plotly_dark",
        height=600,
        xaxis_title="P/L (Preço/Lucro)",
        yaxis_title="ROE (Retorno sobre Patrimônio)"
    )
    
    # Adicionar linha de referência
    fig_scatter.add_hline(y=0.15, line_dash="dash", line_color="yellow", 
                          annotation_text="ROE: 15%")
    fig_scatter.add_vline(x=15, line_dash="dash", line_color="yellow", 
                          annotation_text="P/L: 15")
    
    st.plotly_chart(fig_scatter, use_container_width=True)
    
    # Quadrante de oportunidades
    st.markdown("#### 🎯 Quadrantes de Investimento")
    
    col1, col2, col3, col4 = st.columns(4)
    
    # Q1: Alto ROE, Baixo P/L (MELHOR)
    q1 = dados_filtrados[(dados_filtrados['roe'] > 0.15) & (dados_filtrados['pl'] < 15)]
    with col1:
        st.metric("🟢 Premium (Alto ROE, Baixo P/L)", len(q1))
        if len(q1) > 0:
            st.write(", ".join(q1.head(3).index))
    
    # Q2: Alto ROE, Alto P/L
    q2 = dados_filtrados[(dados_filtrados['roe'] > 0.15) & (dados_filtrados['pl'] >= 15)]
    with col2:
        st.metric("🟡 Growth (Alto ROE, Alto P/L)", len(q2))
        if len(q2) > 0:
            st.write(", ".join(q2.head(3).index))
    
    # Q3: Baixo ROE, Baixo P/L
    q3 = dados_filtrados[(dados_filtrados['roe'] <= 0.15) & (dados_filtrados['pl'] < 15)]
    with col3:
        st.metric("🟠 Value (Baixo ROE, Baixo P/L)", len(q3))
        if len(q3) > 0:
            st.write(", ".join(q3.head(3).index))
    
    # Q4: Baixo ROE, Alto P/L (PIOR)
    q4 = dados_filtrados[(dados_filtrados['roe'] <= 0.15) & (dados_filtrados['pl'] >= 15)]
    with col4:
        st.metric("🔴 Especulação (Baixo ROE, Alto P/L)", len(q4))
        if len(q4) > 0:
            st.write(", ".join(q4.head(3).index))

def comparar_empresas(ticker1, ticker2, dados):
    """
    Compara duas empresas lado a lado
    """
    st.markdown(f"### {ticker1} vs {ticker2}")
    
    col1, col2, col3 = st.columns([1, 1, 1])
    
    metricas = ['cotacao', 'pl', 'pvp', 'roe', 'roic', 'dy', 'mrgliq', 'divbpatr']
    nomes_metricas = ['Cotação', 'P/L', 'P/VP', 'ROE', 'ROIC', 'DY', 'Margem Líq', 'Dív/Pat']
    
    with col1:
        st.markdown(f"#### {ticker1}")
        for metrica, nome in zip(metricas, nomes_metricas):
            valor = dados.loc[ticker1, metrica]
            if metrica in ['roe', 'roic', 'dy', 'mrgliq']:
                st.metric(nome, f"{valor*100:.2f}%")
            else:
                st.metric(nome, f"{valor:.2f}")
    
    with col3:
        st.markdown(f"#### {ticker2}")
        for metrica, nome in zip(metricas, nomes_metricas):
            valor = dados.loc[ticker2, metrica]
            delta = valor - dados.loc[ticker1, metrica]
            
            if metrica in ['roe', 'roic', 'dy', 'mrgliq']:
                st.metric(nome, f"{valor*100:.2f}%", f"{delta*100:.2f}%")
            else:
                st.metric(nome, f"{valor:.2f}", f"{delta:.2f}")
    
    with col2:
        # Gráfico de comparação
        df_comp = pd.DataFrame({
            ticker1: [dados.loc[ticker1, m] for m in metricas],
            ticker2: [dados.loc[ticker2, m] for m in metricas]
        }, index=nomes_metricas)
        
        fig = go.Figure()
        
        fig.add_trace(go.Bar(
            name=ticker1,
            x=nomes_metricas,
            y=df_comp[ticker1],
            marker_color='#00ff88'
        ))
        
        fig.add_trace(go.Bar(
            name=ticker2,
            x=nomes_metricas,
            y=df_comp[ticker2],
            marker_color='#ff0051'
        ))
        
        fig.update_layout(
            title="Comparação de Indicadores",
            template="plotly_dark",
            barmode='group',
            height=400
        )
        
        st.plotly_chart(fig, use_container_width=True)
```

## 🤖 Página 3: Insights com IA

Arquivo `pages/3_🤖_IA_Insights.py`:

```python
import streamlit as st
import anthropic
import pandas as pd
import yfinance as yf
import fundamentus
import json

st.set_page_config(page_title="IA Insights", page_icon="🤖", layout="wide")

st.title("🤖 Análise com Inteligência Artificial")
st.markdown("---")

# Sidebar com configurações
with st.sidebar:
    st.subheader("⚙️ Configurações")
    
    # API Key
    api_key = st.text_input("Chave API Claude:", type="password")
    
    if not api_key:
        st.warning("⚠️ Insira sua chave API da Anthropic")
        st.markdown("[Obter chave API](https://console.anthropic.com/)")
    
    st.markdown("---")
    
    tipo_analise = st.selectbox(
        "Tipo de Análise:",
        ["Análise Completa", "Apenas Valuation", "Apenas Riscos", 
         "Comparação de Empresas", "Recomendação de Carteira"]
    )

# Tabs principais
tab1, tab2, tab3 = st.tabs(["📊 Análise Individual", "🔄 Comparação", "💼 Carteira"])

with tab1:
    st.markdown("### 📊 Análise Individual de Ativo")
    
    ticker = st.text_input("Digite o ticker (ex: PETR4.SA):", "PETR4.SA")
    
    if st.button("🚀 Analisar com IA", type="primary"):
        if not api_key:
            st.error("Por favor, insira sua chave API")
        else:
            with st.spinner("🤖 A IA está analisando..."):
                analise = analisar_ativo_com_ia(ticker, api_key, tipo_analise)
                
                if analise:
                    st.markdown("### 📝 Resultado da Análise")
                    st.markdown(analise)
                    
                    # Botão para download
                    st.download_button(
                        label="📥 Download do Relatório",
                        data=analise,
                        file_name=f"analise_{ticker}_{pd.Timestamp.now().strftime('%Y%m%d')}.md",
                        mime="text/markdown"
                    )

with tab2:
    st.markdown("### 🔄 Comparação de Ativos")
    
    col1, col2 = st.columns(2)
    
    with col1:
        ticker1 = st.text_input("Ticker 1:", "PETR4.SA", key="comp1")
    
    with col2:
        ticker2 = st.text_input("Ticker 2:", "VALE3.SA", key="comp2")
    
    if st.button("⚔️ Comparar", type="primary"):
        if not api_key:
            st.error("Por favor, insira sua chave API")
        else:
            with st.spinner("🤖 Comparando ativos..."):
                comparacao = comparar_ativos_com_ia(ticker1, ticker2, api_key)
                
                if comparacao:
                    st.markdown("### 📊 Comparação Detalhada")
                    st.markdown(comparacao)

with tab3:
    st.markdown("### 💼 Otimização de Carteira com IA")
    
    st.info("🎯 A IA vai sugerir uma carteira otimizada baseada no seu perfil")
    
    col1, col2 = st.columns(2)
    
    with col1:
        perfil = st.selectbox(
            "Perfil de Investidor:",
            ["Conservador", "Moderado", "Arrojado"]
        )
        
        capital = st.number_input(
            "Capital disponível (R$):",
            min_value=1000,
            value=10000,
            step=1000
        )
    
    with col2:
        objetivo = st.selectbox(
            "Objetivo Principal:",
            ["Renda Passiva (Dividendos)", "Crescimento (Valorização)", 
             "Balanceado", "Proteção (Capital Preservation)"]
        )
        
        horizonte = st.selectbox(
            "Horizonte de Investimento:",
            ["Curto Prazo (< 1 ano)", "Médio Prazo (1-3 anos)", 
             "Longo Prazo (> 3 anos)"]
        )
    
    if st.button("🎯 Criar Carteira Personalizada", type="primary"):
        if not api_key:
            st.error("Por favor, insira sua chave API")
        else:
            with st.spinner("🤖 Criando carteira otimizada..."):
                carteira = criar_carteira_ia(perfil, capital, objetivo, horizonte, api_key)
                
                if carteira:
                    st.markdown("### 💼 Sua Carteira Personalizada")
                    st.markdown(carteira)

def analisar_ativo_com_ia(ticker, api_key, tipo_analise):
    """
    Analisa um ativo usando Claude AI
    """
    try:
        # Buscar dados
        ativo = yf.Ticker(ticker)
        hist = ativo.history(period="1y")
        info = ativo.info
        
        # Dados fundamentalistas (se disponível)
        ticker_br = ticker.replace('.SA', '')
        try:
            dados_fund = fundamentus.get_resultado()
            if ticker_br in dados_fund.index:
                fund_data = dados_fund.loc[ticker_br].to_dict()
            else:
                fund_data = {}
        except:
            fund_data = {}
        
        # Preparar contexto
        contexto = f"""
        Análise do ativo {ticker}:
        
        **Dados de Mercado:**
        - Preço Atual: R$ {hist['Close'].iloc[-1]:.2f}
        - Variação 1 ano: {((hist['Close'].iloc[-1] / hist['Close'].iloc[0]) - 1) * 100:.2f}%
        - Máxima 52 semanas: R$ {hist['High'].max():.2f}
        - Mínima 52 semanas: R$ {hist['Low'].min():.2f}
        - Volume médio: {hist['Volume'].mean()/1000000:.2f}M
        
        **Dados Fundamentalistas:**
        {json.dumps(fund_data, indent=2, default=str)}
        
        **Informações da Empresa:**
        - Setor: {info.get('sector', 'N/A')}
        - Indústria: {info.get('industry', 'N/A')}
        - Market Cap: {info.get('marketCap', 'N/A')}
        
        Por favor, forneça uma análise {tipo_analise.lower()} considerando:
        1. Valuation (está caro ou barato?)
        2. Saúde financeira da empresa
        3. Principais riscos
        4. Oportunidades
        5. Recomendação (Comprar/Manter/Vender) com justificativa
        6. Preço-alvo estimado para 12 meses
        
        Seja direto, objetivo e use dados concretos da análise.
        """
        
        # Chamar Claude
        client = anthropic.Anthropic(api_key=api_key)
        
        message = client.messages.create(
            model="claude-sonnet-4-5-20250929",
            max_tokens=3000,
            messages=[{"role": "user", "content": contexto}]
        )
        
        return message.content[0].text
        
    except Exception as e:
        st.error(f"Erro na análise: {e}")
        return None

def comparar_ativos_com_ia(ticker1, ticker2, api_key):
    """
    Compara dois ativos usando IA
    """
    try:
        # Buscar dados de ambos
        dados1 = buscar_dados_completos(ticker1)
        dados2 = buscar_dados_completos(ticker2)
        
        contexto = f"""
        Compare os seguintes ativos:
        
        **{ticker1}:**
        {json.dumps(dados1, indent=2, default=str)}
        
        **{ticker2}:**
        {json.dumps(dados2, indent=2, default=str)}
        
        Forneça:
        1. Comparação de valuation
        2. Qual tem melhor saúde financeira?
        3. Qual tem maior potencial de valorização?
        4. Qual é mais arriscado?
        5. Qual você recomendaria e por quê?
        6. Em que cenários cada um seria melhor escolha?
        
        Seja analítico e use os dados fornecidos.
        """
        
        client = anthropic.Anthropic(api_key=api_key)
        
        message = client.messages.create(
            model="claude-sonnet-4-5-20250929",
            max_tokens=3000,
            messages=[{"role": "user", "content": contexto}]
        )
        
        return message.content[0].text
        
    except Exception as e:
        st.error(f"Erro na comparação: {e}")
        return None

def criar_carteira_ia(perfil, capital, objetivo, horizonte, api_key):
    """
    Cria carteira personalizada com IA
    """
    try:
        # Buscar universo de investimento
        dados_mercado = fundamentus.get_resultado()
        
        # Filtrar top 50 por liquidez
        top_50 = dados_mercado.nlargest(50, 'liquidezmediadiaria')
        
        contexto = f"""
        Crie uma carteira de investimentos personalizada com as seguintes características:
        
        **Perfil do Investidor:** {perfil}
        **Capital Disponível:** R$ {capital:,.2f}
        **Objetivo Principal:** {objetivo}
        **Horizonte de Investimento:** {horizonte}
        
        **Universo de Investimento (Top 50 por liquidez):**
        {top_50[['cotacao', 'pl', 'pvp', 'roe', 'dy', 'mrgliq']].to_string()}
        
        Por favor, sugira:
        1. Entre 5 e 10 ações para compor a carteira
        2. Percentual de alocação para cada ativo
        3. Quantidade de ações a comprar
        4. Justificativa para cada escolha
        5. Diversificação setorial
        6. Risco estimado da carteira (baixo/médio/alto)
        7. Retorno esperado anualizado
        8. Estratégia de rebalanceamento
        
        Apresente em formato de tabela e seja específico nos valores.
        """
        
        client = anthropic.Anthropic(api_key=api_key)
        
        message = client.messages.create(
            model="claude-sonnet-4-5-20250929",
            max_tokens=4000,
            messages=[{"role": "user", "content": contexto}]
        )
        
        return message.content[0].text
        
    except Exception as e:
        st.error(f"Erro ao criar carteira: {e}")
        return None

def buscar_dados_completos(ticker):
    """
    Busca todos os dados disponíveis de um ativo
    """
    ativo = yf.Ticker(ticker)
    hist = ativo.history(period="1y")
    info = ativo.info
    
    ticker_br = ticker.replace('.SA', '')
    try:
        dados_fund = fundamentus.get_resultado()
        if ticker_br in dados_fund.index:
            fund = dados_fund.loc[ticker_br].to_dict()
        else:
            fund = {}
    except:
        fund = {}
    
    return {
        'preco_atual': hist['Close'].iloc[-1],
        'variacao_ano': ((hist['Close'].iloc[-1] / hist['Close'].iloc[0]) - 1) * 100,
        'maxima_52s': hist['High'].max(),
        'minima_52s': hist['Low'].min(),
        'volume_medio': hist['Volume'].mean(),
        'fundamentalista': fund,
        'info': {k: v for k, v in info.items() if k in ['sector', 'industry', 'marketCap']}
    }
```

Continuo no próximo prompt com a página de relatórios e conclusão! 🚀

Quer que eu continue?

## 📋 Página 4: Geração de Relatórios

Arquivo `pages/4_📋_Relatórios.py`:

```python
import streamlit as st
import plotly.graph_objects as go
from reportlab.lib.pagesizes import A4
from reportlab.lib import colors
from reportlab.lib.units import cm
from reportlab.platypus import SimpleDocTemplate, Table, TableStyle, Paragraph, Spacer, PageBreak
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from io import BytesIO
import pandas as pd
import yfinance as yf
from datetime import datetime

st.set_page_config(page_title="Relatórios", page_icon="📋", layout="wide")

st.title("📋 Geração de Relatórios")
st.markdown("---")

# Sidebar
with st.sidebar:
    st.subheader("⚙️ Configurações do Relatório")
    
    tipo_relatorio = st.selectbox(
        "Tipo de Relatório:",
        ["Carteira Completa", "Análise Individual", "Comparativo Setorial", 
         "Performance Mensal"]
    )
    
    incluir_graficos = st.checkbox("Incluir Gráficos", value=True)
    incluir_analise_ia = st.checkbox("Incluir Análise IA", value=False)
    
    st.markdown("---")
    
    periodo = st.selectbox(
        "Período:",
        ["Último Mês", "Últimos 3 Meses", "Últimos 6 Meses", "Último Ano"]
    )

st.markdown("### 📝 Configurar Relatório")

# Seleção de ativos
ativos_selecionados = st.multiselect(
    "Selecione os ativos para o relatório:",
    ["PETR4.SA", "VALE3.SA", "ITUB4.SA", "BBDC4.SA", "MGLU3.SA", 
     "WEGE3.SA", "RENT3.SA", "B3SA3.SA"],
    default=["PETR4.SA", "VALE3.SA"]
)

if st.button("📄 Gerar Relatório PDF", type="primary"):
    if not ativos_selecionados:
        st.error("Selecione pelo menos um ativo")
    else:
        with st.spinner("📊 Gerando relatório..."):
            pdf_buffer = gerar_relatorio_pdf(
                ativos_selecionados, 
                tipo_relatorio, 
                incluir_graficos
            )
            
            if pdf_buffer:
                st.success("✅ Relatório gerado com sucesso!")
                
                st.download_button(
                    label="📥 Download PDF",
                    data=pdf_buffer,
                    file_name=f"relatorio_financeiro_{datetime.now().strftime('%Y%m%d_%H%M')}.pdf",
                    mime="application/pdf"
                )

# Preview do relatório
st.markdown("---")
st.markdown("### 👁️ Preview do Conteúdo")

if ativos_selecionados:
    for ticker in ativos_selecionados:
        with st.expander(f"📊 {ticker}"):
            mostrar_preview_ativo(ticker)

def gerar_relatorio_pdf(ativos, tipo, incluir_graficos):
    """
    Gera relatório PDF profissional
    """
    try:
        buffer = BytesIO()
        doc = SimpleDocTemplate(buffer, pagesize=A4)
        elementos = []
        
        # Estilos
        styles = getSampleStyleSheet()
        titulo_style = ParagraphStyle(
            'CustomTitle',
            parent=styles['Heading1'],
            fontSize=24,
            textColor=colors.HexColor('#00ff88'),
            spaceAfter=30
        )
        
        # Cabeçalho
        elementos.append(Paragraph("Relatório de Análise Financeira", titulo_style))
        elementos.append(Paragraph(f"Data: {datetime.now().strftime('%d/%m/%Y %H:%M')}", 
                                   styles['Normal']))
        elementos.append(Paragraph(f"Tipo: {tipo}", styles['Normal']))
        elementos.append(Spacer(1, 20))
        
        # Sumário Executivo
        elementos.append(Paragraph("Sumário Executivo", styles['Heading2']))
        elementos.append(Paragraph(
            f"Este relatório apresenta análise detalhada de {len(ativos)} ativos "
            f"selecionados, considerando indicadores fundamentalistas e técnicos.",
            styles['Normal']
        ))
        elementos.append(Spacer(1, 20))
        
        # Análise de cada ativo
        for ticker in ativos:
            elementos.extend(adicionar_analise_ativo(ticker, styles))
            elementos.append(PageBreak())
        
        # Conclusão
        elementos.append(Paragraph("Conclusão e Recomendações", styles['Heading2']))
        elementos.append(Paragraph(
            "Com base nas análises apresentadas, recomendamos uma estratégia "
            "diversificada considerando o perfil de risco do investidor.",
            styles['Normal']
        ))
        
        # Gerar PDF
        doc.build(elementos)
        buffer.seek(0)
        return buffer
        
    except Exception as e:
        st.error(f"Erro ao gerar PDF: {e}")
        return None

def adicionar_analise_ativo(ticker, styles):
    """
    Adiciona análise de um ativo ao relatório
    """
    elementos = []
    
    # Buscar dados
    ativo = yf.Ticker(ticker)
    hist = ativo.history(period="1y")
    
    # Título da seção
    elementos.append(Paragraph(f"Análise: {ticker}", styles['Heading2']))
    elementos.append(Spacer(1, 10))
    
    # Tabela de dados
    dados_tabela = [
        ['Métrica', 'Valor'],
        ['Preço Atual', f"R$ {hist['Close'].iloc[-1]:.2f}"],
        ['Variação 1Y', f"{((hist['Close'].iloc[-1]/hist['Close'].iloc[0])-1)*100:.2f}%"],
        ['Máxima 52s', f"R$ {hist['High'].max():.2f}"],
        ['Mínima 52s', f"R$ {hist['Low'].min():.2f}"],
        ['Volume Médio', f"{hist['Volume'].mean()/1000000:.2f}M"]
    ]
    
    tabela = Table(dados_tabela)
    tabela.setStyle(TableStyle([
        ('BACKGROUND', (0, 0), (-1, 0), colors.HexColor('#1e2130')),
        ('TEXTCOLOR', (0, 0), (-1, 0), colors.HexColor('#00ff88')),
        ('ALIGN', (0, 0), (-1, -1), 'CENTER'),
        ('FONTNAME', (0, 0), (-1, 0), 'Helvetica-Bold'),
        ('FONTSIZE', (0, 0), (-1, 0), 12),
        ('BOTTOMPADDING', (0, 0), (-1, 0), 12),
        ('BACKGROUND', (0, 1), (-1, -1), colors.whitesmoke),
        ('GRID', (0, 0), (-1, -1), 1, colors.black)
    ]))
    
    elementos.append(tabela)
    elementos.append(Spacer(1, 20))
    
    return elementos

def mostrar_preview_ativo(ticker):
    """
    Mostra preview da análise de um ativo
    """
    ativo = yf.Ticker(ticker)
    hist = ativo.history(period="1y")
    
    col1, col2, col3 = st.columns(3)
    
    with col1:
        st.metric("💰 Preço Atual", f"R$ {hist['Close'].iloc[-1]:.2f}")
    
    with col2:
        var = ((hist['Close'].iloc[-1] / hist['Close'].iloc[0]) - 1) * 100
        st.metric("📊 Var. 1 Ano", f"{var:.2f}%")
    
    with col3:
        vol = hist['Volume'].mean() / 1000000
        st.metric("📈 Vol. Médio", f"{vol:.1f}M")
    
    # Gráfico simples
    fig = go.Figure()
    fig.add_trace(go.Scatter(
        x=hist.index,
        y=hist['Close'],
        mode='lines',
        name='Preço',
        line=dict(color='#00ff88')
    ))
    
    fig.update_layout(
        title=f"Performance {ticker}",
        template="plotly_dark",
        height=300
    )
    
    st.plotly_chart(fig, use_container_width=True)
```

## 🚀 Como Executar o Dashboard

### 1. Salve todos os arquivos na estrutura correta

### 2. Execute o comando:

```bash
streamlit run app.py
```

### 3. Acesse no navegador:

```
http://localhost:8501
```

## 🎨 Personalizações Avançadas

### Tema Dark Customizado

Crie um arquivo `.streamlit/config.toml`:

```toml
[theme]
primaryColor = "#00ff88"
backgroundColor = "#0e1117"
secondaryBackgroundColor = "#1e2130"
textColor = "#ffffff"
font = "sans serif"

[server]
headless = true
port = 8501
```

### Adicionar Logo Personalizado

```python
from PIL import Image

logo = Image.open("logo.png")
st.sidebar.image(logo, use_container_width=True)
```

## 📱 Deploy na Nuvem (Grátis!)

### Opção 1: Streamlit Cloud

1. Suba seu código para GitHub
2. Acesse [share.streamlit.io](https://share.streamlit.io)
3. Conecte seu repositório
4. Deploy automático! 🎉

### Opção 2: Heroku

```bash
# Criar Procfile
echo "web: streamlit run app.py --server.port=$PORT" > Procfile

# Deploy
heroku create seu-dashboard-financeiro
git push heroku main
```

### Opção 3: Railway

1. Importe projeto do GitHub
2. Railway detecta Streamlit automaticamente
3. Deploy instantâneo!

## 💡 Funcionalidades Extras Que Você Pode Adicionar

### 1. Alertas por Email 📧

```python
import smtplib
from email.mime.text import MIMEText

def enviar_alerta(ticker, mensagem):
    """
    Envia alerta por email quando condições são atendidas
    """
    msg = MIMEText(f"Alerta para {ticker}: {mensagem}")
    msg['Subject'] = f"🚨 Alerta de Trading - {ticker}"
    msg['From'] = "seu-email@gmail.com"
    msg['To'] = "destino@gmail.com"
    
    with smtplib.SMTP_SSL('smtp.gmail.com', 465) as smtp:
        smtp.login("seu-email@gmail.com", "sua-senha")
        smtp.send_message(msg)
```

### 2. Integração com Telegram 💬

```python
import telegram

def enviar_telegram(mensagem):
    """
    Envia mensagem via bot do Telegram
    """
    bot = telegram.Bot(token='SEU_TOKEN')
    bot.send_message(chat_id='SEU_CHAT_ID', text=mensagem)
```

### 3. Backtesting Visual 📈

```python
import bt

def fazer_backtest(ticker, estrategia):
    """
    Executa backtest de estratégia
    """
    dados = yf.Ticker(ticker).history(period="5y")
    
    # Definir estratégia
    strategy = bt.Strategy(
        'MinhaEstrategia',
        [bt.algos.RunMonthly(),
         bt.algos.SelectAll(),
         bt.algos.WeighEqually(),
         bt.algos.Rebalance()]
    )
    
    # Executar backtest
    test = bt.Backtest(strategy, dados)
    resultado = bt.run(test)
    
    return resultado
```

## 🎯 Dicas de Performance

### 1. Use Cache para Dados 💾

```python
@st.cache_data(ttl=3600)  # Cache de 1 hora
def buscar_dados_historicos(ticker):
    return yf.Ticker(ticker).history(period="1y")
```

### 2. Carregamento Lazy de Páginas ⚡

```python
if st.session_state.get('pagina_atual') == 'analise':
    # Carrega apenas quando necessário
    carregar_analise_fundamentalista()
```

### 3. Otimize Gráficos 📊

```python
# Use decimation para grandes datasets
fig.update_traces(
    x=dados['data'][::10],  # Pega 1 a cada 10 pontos
    y=dados['preco'][::10]
)
```

## 🔒 Segurança e Boas Práticas

### Nunca exponha suas API Keys!

```python
import os
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.getenv('ANTHROPIC_API_KEY')
```

Crie um arquivo `.env`:
```
ANTHROPIC_API_KEY=sua_chave_aqui
```

E adicione ao `.gitignore`:
```
.env
*.pyc
__pycache__/
```

## 📊 Monitoramento e Analytics

Adicione Google Analytics ao seu dashboard:

```python
# Adicionar ao head da página
st.markdown("""
    <!-- Google Analytics -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'GA_MEASUREMENT_ID');
    </script>
""", unsafe_allow_html=True)
```

## 🎓 Recursos Para Aprender Mais

**Documentação Oficial:**
- [Streamlit Docs](https://docs.streamlit.io)
- [Plotly Python](https://plotly.com/python/)
- [yFinance](https://pypi.org/project/yfinance/)

**Tutoriais Recomendados:**
- Canal Data Professor (YouTube)
- Coding is Fun (Dashboard tutorials)
- Streamlit Gallery (exemplos prontos)

## 💭 Conclusão

Criar um dashboard interativo com Python é mais fácil do que parece! Com Streamlit, você tem uma ferramenta poderosa que:

✅ **Não requer conhecimento de HTML/CSS/JavaScript**  
✅ **Deploy gratuito em minutos**  
✅ **Atualização em tempo real**  
✅ **100% customizável**  
✅ **Responsivo (mobile-friendly)**  

O dashboard que criamos hoje é apenas o começo. Você pode expandir com:

- 🤖 Mais integrações com IA
- 📊 Análises mais sofisticadas
- 🔔 Sistema de alertas inteligentes
- 📱 App mobile com Streamlit
- 🌐 API própria para outros sistemas

**Lembre-se:** ⚠️ Este é um projeto educacional. Sempre faça sua própria análise antes de investir e nunca invista mais do que pode perder!

---

## 🎯 Próximos Passos

No próximo artigo, vou mostrar:
- Como integrar trading automatizado ao dashboard
- Sistema de backtesting visual avançado
- Machine Learning para previsão de preços
- Deploy profissional com Docker + AWS

---

**Gostou do conteúdo?** 
- 🔔 Inscreva-se para mais tutoriais de Python + Finanças
- 💬 Deixe nos comentários: qual funcionalidade você gostaria de ver no dashboard?
- 🚀 Compartilhe com quem precisa visualizar dados financeiros!
- ⭐ Dê uma estrela no repositório GitHub (link na descrição)

**#Dashboard #Python #Streamlit #AnaliseFinanceira #IA #DataVisualization #InteligenciaArtificial #MercadoFinanceiro #Coding #DataScience**

---

**📁 Código Completo:** Todo o código deste tutorial está disponível no meu [GitHub](https://github.com/seu-usuario/dashboard-financeiro-ia)

**🎥 Video Tutorial:** Assista a implementação completa no meu [canal do YouTube](https://youtube.com/seu-canal)

---

*Desenvolvido com ❤️ por Leonardo | Engenharia Financeira com IA*