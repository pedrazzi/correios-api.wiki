# Documentação API Correios

Documentação da biblioteca `PHP` para consulta dos dados dos Correios.

## Instalação

Execute o seguinte comando para instalar esta biblioteca:

```bash
composer require pedrazzi/correios-api
```

## Como utilizar

Você deve adicionar o autoload.php do composer no seu arquivo PHP.

```php
require 'vendor/autoload.php';
```

## Serviços
Documentação dos serviços disponíveis.

### Rastrear Encomendas
Ratreia o objeto/encomenda enviada pelos Correios.
```php
require 'vendor/autoload.php';

use Pedrazzi\Correios\Rastro;

// instancia a classe de rastreio
$rastro = new Rastro();

// Obtém os eventos do objeto QM172482092BR
$result = $rastro->get('QM172482092BR');
```
### Localizar CEP/Endereço
Busca endereços/cep na base da dados dos Correios.
```php
require 'vendor/autoload.php';

use Pedrazzi\Correios\Cep;

// instancia a classe de ceps e endereço
$cep = new Cep();

// Obtém os endereços do CEP 01153000
$result_cep = $cep->get('01153000');

// Obtém todos CEPs com o endereço Avenida São Paulo
$result_end = $cep->get('Avenida São Paulo');
```