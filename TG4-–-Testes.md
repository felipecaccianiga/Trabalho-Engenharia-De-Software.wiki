## Teste Caixa-Branca

### Técnica Todos-nós
```
package com.mackenzie.faturaenergia.model;

import java.time.LocalDate;

/**
 *
 * @author Gustavo
 */
public class Calculadora {
    
    /* Metodos */
    
    public double calcularFatura(double mtInValorMedicao) {
             
        /* Declaracao de variaveis */
        double valorTarifaBase = 0.80;
        double multiplicadorTarifa;
        double descontoConsumo = 0.00;
        double mtOutValorFatura;
        
        
        // Coleta mes da medicao         
        LocalDate dataHoje = LocalDate.now();
        int mesMedicao = dataHoje.getMonthValue(); 
        
        
        /*  Verifica Mes de calculo para definir a bandeira e multiplicador
            da tarifa */
        if (mesMedicao >= 4 && mesMedicao <= 6) {
            
            multiplicadorTarifa = 1.5;
        }
        else if (mesMedicao >= 7 && mesMedicao <= 9){
            multiplicadorTarifa = 2.0;
        }
        else {
            multiplicadorTarifa = 1.0;
        }
        
        
        /* Verifica se o consumo (MWh) merece desconto */
        if (mtInValorMedicao < 300) {
            descontoConsumo = 0.10;
        }
                
        /* Calcula fatura */
        mtOutValorFatura = (((valorTarifaBase * multiplicadorTarifa) * mtInValorMedicao) * (1 - descontoConsumo));
        
        /* Retorno do metodo */
        return mtOutValorFatura;
    }
    
}
```
### Fluxo de controle

![Imagem2](https://user-images.githubusercontent.com/56848726/143665717-0a24337b-9c02-45c3-97b0-e34a5ea6e02a.jpg)


### Caso de Teste
![Imagem3](https://user-images.githubusercontent.com/56848726/143665736-fcf1e93f-5700-4395-9dfc-d60fc4f4bc0d.png)
