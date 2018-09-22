Welcome to the course-time-series wiki!

Curso Séries temporais
===

# Introdução

## Exemplo de Séries Temporais

## Importando Série

# Fundamento de Estatística

## Média, Mediana, Desvio Padrão

## Notação

## Passeio Aleatório

# Análise Exploratória

## Medidas centrais

```javascript=
head(sunspots)
summary(sunspots)
start(sunspots)
end(sunspots)
windows(sunspots,start=c(1749,1),end=c(1763,12))
print(sunspots)
frequency(sunspots)
lenght(sunspots)
```

Pode verificar algumas estatísticas com média, variância, mediana.

## Gráficos básicos

```javascript=
plot(sunspots)
hist(sunspots)
boxplot(sunspots)
```

Carregar dados

require(forecast)
require(ggplot2)

```javascript=
autoplot(Airpassengers)
sun2 <- windows(sunspots,start=c(1749,1),end=c(1763,12))
plot(sun2)
autoplot(sun2)
```

# Conceitos Fundamentais

## Séries Estacionárias

- Média não dependem do (t)
- Covariancia não mudam durante o tempo (t)


:::warning
Por que as séries precisam ser estacionárias?
:::
R.: Porque os modelos foram construídos baseados nesta hipótes.
:::warning
Por que os modelos foram baseados nesta hipótese?
:::
R.: Porque estes conceitos permitem fazer a estimação baseado em conceitos mais estáveis, caso contrário ao mudar a média a estimação mudaria. 

:::danger
**Obs.:** nem todo modelo necessita desta hipótese.
:::


Transformações podem garantir a estacionariedade;

Como identificar a estacionariedade?
- Graficamente
- Testes
    - Dick-Fuller
    - KPSS
    - Phillips-Perron

## Componentes de uma série temporal

- Tendência
    - aumento ou diminuição ao longo do prazo 
- Sazonalidade
    - ocorre em intervalos fixos
- Ciclo
    - crises econômicas, ocorre sem intervalo fixo
- Erro
    - é componente aleatória de média 0 e variância $\sigma$

Modelo pode ser colocado da seguinte forma

$X_t = T_t + S_t + e_t + C_t$


## Correlação

Mostra a relação entre as variáveis e varia de -1 a 1, sendo que 0 é sinal que não há correlação.

## Coeficiente de determinação - R2

Mostra o quanto o modelo é explicado pelas variáveis explanatórias (independentes).

Este valor é o quadrado da correlação.

Num problema de série temporal não há relação de $X$ e $Y$, mas trata da relação entre $X_t$ e $Y_t$, chamada de autocorrelação.

## Autocorrelação

Mede com a mesma variável está relacionada no tempo. É possível verificar qual a correlação entre o dado de hoje (t) e ontem (t-1), a correlação entre hoje (t) e antes de ontem (t-2).

Dados aletaórios -> não apresentam autocorrelação.

## Resíduo, valor ajustado e erro

Resíduo é a diferença entre o valor real e o valor ajustado.

hold out -> separar os dados entre dados de treino (modelo) e teste (performance). 

# Avaliando Séries

## Avaliando Resíduos

- Não deve existir autocorrelação nos resíduos.
    - Se existir, quer dizer que ainda existe informação que precisa ser modelada
- Deve ter média 0.
- Usar teste de Ljung-Box Test

## Resíduos no R

Carregar os pacotes `ggplot2` e `forecast`.

```javascript=
autoplot(presidents)
prev <- auto.arima(presidents)
print(prev.residual)

# verifica o gráfico dos resíduos
autoplot(prev.residual)
var(prev.residual)
mean(as.vector(prev.residual), na.rm=T)

# verifica o gráfico de autocorrelação
acf(prev.residual, na.action= na.pass)

# faz o teste de Ljung-Box
checkresiduals(prev.residual)

# faz o teste de normalidade
shapiro.test(prev.residual)

```

Carregar urca e forecast

```javascript=
test <- ur.kpss(Airpassengers)
print(test)

air.diff = diff(Airpassengers)
test2 <- ur.kpss(air.diff)
# esta diferença é suficiente para a estacionariedade

# verifica a quantidade de diferenças que precisa 
# utilizar nos dados
ndiffs(Airpassengers)

par(mfrow=c(2,1))
plot(Airpassengers)
plot(air.diff)
```

## Decomposição

Modelo pode ser colocado da seguinte forma

$X_t = T_t + S_t + e_t + C_t$

Há dois modelos de decomposição:
- Aditivo
    - quando a tendência ou a sazonalidade não são proporcionais ao nível da série;
- Multiplicativo
    - quando a tendência ou a sazonalidade são proporcionais ao nível da série;

Há três tipos de decomposição
- Clássica
- X13Arima
- STL - Suporta qq tipo de sazonalidade

## Transformações

Obj.: dados mais simples e melhorar modelo preditivo. 

Os dados transformados servem apenas para modelagem, não para interpretação.

Tipos de transformações
- Diferenciação
    - diferença entre 'lags'
- Media Móveis
    - suaviza
    - reduz outliers
    - reduz efeitos sazonais
- Logatimas
- Potências
- Box-Cox


## Transformações no R


Chamar `forecast` e `ggplot2`

```javascript=

require(forecast)
require(ggplot2)

autoplot(AirPassengers)

t1 <- BoxCox(AirPassengers, lambda=0)
autoplot(t1)

t2 <- BoxCox(AirPassengers, lambda=0.1)
autoplot(t2)

lbd <- BoxCox.lambda(AirPassengers)
t3 <- BoxCox(AirPassengers, lambda=lbd)
autoplot(t3)

t4 <- diff(AirPassengers)
autoplot(t4)

t5 <- log10(AirPassengers)
autoplot(t5)

split.screen(figs=c(2,2))
screen(1)
plot(t1)
screen(2)
plot(t2)
screen(3)
plot(t3)
screen(4)
plot(t4)
close.screen(all=T)
dev.off() # ou pode usar isso

```

## Aplicações de médias móveis

```javascript=
autoplot(fdeaths)

fdeaths2 = ma(fdeaths, order=5)
autoplot(fdeaths2)

fdeaths3 <- ma(fdeaths, order=12)
autoplot(fdeaths3)

fdeaths4 <- tsclean(fdeaths)
# Identify and replace outliers and 
# missing values in a time series
autoplot(fdeaths4)

plot(fdeaths)
lines(fdeaths2, col = "red")
lines(fdeaths3, col = "blue")
lines(fdeaths4, col = "green")

legend("topright", 
legend = c("Orig", "MA5", "MA12", "TSC"),
col = c("black", "red", "blue", "green"), 
lty=1.2, cex=0.8)

```

# Previsão

- Previsão não significa que acertará, mas que busca diminuir o erro.
- Busca ser o mais eficiente possível, isto é, utilizar o modelo mais simples.
- Procura-se um padrão para que aumente a probabilidade de acerto.
- Quanto mais longe o dado, menor o peso na previsão, em geral.


Bom Modelo
- Analisar erros
- Avaliar performance (MAE, RMSE, etc)
- Avaliar métrica (AIC, BIC)

**Tipos de previsões**
![previsoes](https://i1.wp.com/diariodefilosofocom.files.wordpress.com/2018/09/tiposdeprevisao.png?ssl=1&w=450 =800x300)

### Modelo NAIVE

A previsão é o último valor obtido.

O Naive sazional vai copiar os valores obtidos no período especificado. Então a previsão de Jan de 2019 será utilizado o valor de janeiro de 2018.

```javascript=

```

### Modelo de Média

A previsão é a linear baseada na média.

É possível fazer um corte dos dados pra pegar médias dos últimos períodos, baseado na hipótese que os últimos períodos possuem mais informação que o restante da série.

```javascript=
require(forecast)
require(ggplot2)

autoplot(fdeaths)
mean(fdeaths)
prev = meanf(fdeaths, h=5)
print(prev)
autoplot(prev)

# Vamos utilizar somentes os últimos anos
fdeaths2 <- window(fdeaths, start=c(1976,1), end=c(1979,12))
autoplot(fdeaths2)
mean(fdeaths2)
prev2 = meanf(fdeaths2, h=5)
print(prev2)
autoplot(prev)


#Comparando
plot(prev)
lines(prev2$mean, col="red")
```

### Drift

A ideia é utilizar uma interpolação. Pode-se pegar o ponto inicial e final e construir uma reta que será utilizada como modelo para previsão.

```javascript=
# Drift

autoplot(austres)
# Pega o último valor
prev = rwf(austres, h=12, drift= F)
autoplot(prev)
# Faz a interpolação com 1 e ultimo ponto
prev2 = rwf(austres, h=12, drift= T)
autoplot(prev2)

print(prev2)
```

# Modelos Avançados


## Suavização Exponencial

### Princípios Básicos
- As observações passadas possuem pesos
- Quanto mais recentes, maiores os pesos
- Utiliza médias que reduzem quanto mais distantes são as observações
- O parâmetro $\alpha$ determina o índice de redução: valor entre 0 e 1.
    - Próximo de zero: observações antigos têm maior peso
    - Próximo de um: observações recentes têm maior peso.


### Tendência Linear de Hold (1957)
- Suavização exponencial para dados com tendência
- Gera uma tendência linear para o futuro


### Tendência Amortecida
- Gardner and Mackenzie (1985)
- Há um parâmetro para amortecimento e não deixa a série não cresce até o infinito


### Holt-Winters Sazonal
- Inclui captura de sazonalinalidade
- Ideal também para tendência
- Aditivo: para variação sazonal constante
- Multiplicativo: variação sazonal varia na série
- Não necessita estacionariedade

Função ETS(Error, trend, Sazonal)

Função no R
```javascript=
# Suavaização Exponencial

autoplot(austres)
mdl1 = holt(austres, h=16)
autoplot(mdl1)

mdl1$model

mdl2 <- holt(austres, h=16, alpha=0.2)
autoplot(mdl2)

plot(mdl1)
lines(mdl2$mean, col="red")

#damped = amortecido
mdl3 <- holt(austres, damped = T, phi=0.9, h=16)
autoplot(mdl3)

mdl4 <- holt(austres, damped = T, phi=0.8, h=16)
autoplot(mdl4)

#comparando
plot(mdl3)
lines(mdl4$mean, col = "red")

print(mdl3$mean)
print(mdl4$mean)

mdl5 <- hw(JohnsonJohnson, seasonal="additive", h=16)
autoplot(mdl5)

mdl6 <- hw(JohnsonJohnson, seasonal="multiplicative", 
h=16)
autoplot(mdl6)

plot(mdl5)
lines(mdl6$mean, col = "red")

#Modelo com amortecimento
mdl7 <- hw(JohnsonJohnson, seasonal="multiplicative", 
damped = T, phi=0.9, h=16)
autoplot(mdl7)

mdl8 <- ets(JohnsonJohnson)
print(mdl8)

prev <- forecast(mdl8, h=6, levels=c(85,90))
autoplot(prev)
print(prev$mean)

autoplot(mdl8$residuals)
autoplot(mdl8$fitted)

autoplot(decompose(JohnsonJohnson))

mdl9 <- ets(JohnsonJohnson, model="ZAA", damped=T)
print(mdl9)

mdl10 <- ets(JohnsonJohnson, model="ZZZ", damped=T)
print(mdl10)
```
Como definir os valores de model?

![image alt](https://i1.wp.com/diariodefilosofocom.files.wordpress.com/2018/09/modelopar.jpg?ssl=1&w=450 =600x300)


### ARIMA

- Robusto: utilizado em qualquer tipo de série temporal
- Dados estáveis com poucos outliers
- Requer estacionariedade dos dados
    - 1ª Ordem
    - 2ª Ordem
- ARIMA NÂO SAZONAL
    - AR: autoregressiva, avaliar a relação entre os lags (correlação);
    - I: integração que aplica a diferença, se necessário;
    - MA: média móvel que avalia os erros entre os períodos e extrai esses erros;
    - O Arima é representado por ARIMA(p,d,q).
- ARIMA SAZONAL
    - ARIMA(p,d,q)(P,D,Q) onde os últimos parâmetros referem-se a parte sazonal.
- Melhor Modelo
    - Avaliado pelo BIC, AIC, tal que quanto menor, melhor.
- Processo
    - Explorar
    - Estabilizar
    - Modelar
    - Avaliar Resíduos
    - Prever
- Funções no R
    - arima - R base
    - Arima - Forecast

#### Autoarima (R)

- A definição dos parâmetros não é fácil;
- Podemos testar vários modelos e comparar o BIC e AIC
- A função autoarima faz o teste de vários modelos
- autoarima
    - Para melhorar o desempenho do programa o auto.arima já vem com a opção TRUE para eles.
        - stepwise=FALSE
        - aproximation=FASE
        - seasonal=FALSE (senão existir elemento sazonal)
    - trace (se for True então mostra os modelos testados)
    - max.p e max.q, valores máximos dos parâmetros
    - start.p e start.q, valores iniciais dos parâmetros

```javascript=
modelo <- auto.arima(co2, trace = T)
print(modelo)
# Best model: ARIMA(1,1,1)(1,1,2)[12]     
# AIC=180.78   AICc=180.97   BIC=205.5

modelo2 <- auto.arima(co2, trace = T, stepwise=F, approximation=F)
print(modelo2)
# Best model: ARIMA(0,1,3)(0,1,1)[12]  
# AIC=176.86   AICc=177   BIC=197.47

prev1 <- forecast(modelo, h=12)
autoplot(prev1)

prev2 <- forecast(modelo2, h=12)
autoplot(prev2)

print(prev1)
print(prev2)

plot(prev1)
lines(prev2$mean, col="red")
```

### Regressão

- Função lm() ou tslm()
- Uso de váriaveis dependentes e indepentes
- Teste para seleção de variáveis: CV, AIC, BIC, R2Adj.

```javascript
#### Regressão

plot(Seatbelts)

x1 <- tslm(DriversKilled ~ trend, data=Seatbelts)
x2 <- tslm(DriversKilled ~ season, data=Seatbelts)
x3 <- tslm(DriversKilled ~ trend + season, data=Seatbelts)

#verifica as medidas pra escolha de modelo
CV(x1)
CV(x2)
CV(x3)
#previsão baseada na regressão
r1 <- forecast(x1, h=12)
r2 <- forecast(x2, h=12)
r3 <- forecast(x3, h=12)

autoplot(r1)
autoplot(r2)
autoplot(r3)

plot(r1)
lines(r2$mean, col="red")
lines(r3$mean, col="blue")
legend("topright", legend=c("Tend","Sazon","Tend+Sazon"),
       col=c("black","red","blue"),lty=1.2, cex=0.8)

```
### Redes Neurais

Uma rede neural artificial é composta por várias unidades de processamento, cujo funcionamento é bastante simples. Essas unidades, geralmente são conectadas por canais de comunicação que estão associados a determinado peso. As unidades fazem operações apenas sobre seus dados locais, que são entradas recebidas pelas suas conexões. O comportamento inteligente de uma Rede Neural Artificial vem das interações entre as unidades de processamento da rede.

A operação de uma unidade de processamento, proposta por McCullock e Pitts em 1943, pode ser resumida da seguinte maneira:

- Sinais são apresentados à entrada;
- Cada sinal é multiplicado por um número, ou peso, que indica a sua influência na saída da unidade;
- É feita a soma ponderada dos sinais que produz um nível de atividade;
- Se este nível de atividade exceder um certo limite (threshold) a unidade produz uma determinada resposta de saída.

Suponha que tenhamos p sinais de entrada $X_1$, $X_2$, ..., $X_p$ e pesos $w_1$, $w_2$, ..., $w_p$ e limitador t; com sinais assumindo valores booleanos (0 ou 1) e pesos valores reais.

Neste modelo, o nível de atividade a é dado por:

$a$ = $w_1$ $X_1$ + $w_2$ $X_2$ + ... + $w_p$ $X_p$

A saída $y$ é dada por:

- y = 1, se a >= t ou
- y = 0, se a < t.

A maioria dos modelos de redes neurais possui alguma regra de treinamento, onde os pesos de suas conexões são ajustados de acordo com os padrões apresentados. Em outras palavras, elas aprendem através de exemplos.

## Autoregressive Neural Networking (NNAR)

- Não gera intervalos, apenas estimativas pontuais;
- Parâmetros principais
    - nós internos
    - intervalo de entrada

Programa no R
```javascript=
# Rede Neural Autoregressivo

modelo <- nnetar(co2)
print(modelo)

prev = forecast(modelo, h=24)
print(prev)

autoplot(prev)
```

### Incluindo varíavel explanatória

Podemos incluir uma variável explanatória através da opção `xreg`, encontrada na função `auto.arima`, `Arima` e `nnetar`.



