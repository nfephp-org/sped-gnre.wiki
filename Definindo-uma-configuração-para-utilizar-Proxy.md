Para definir um servidor proxy para ser utilizado na comunicação com a SEFAZ é muito simples, basta definir os valores em sua classe de configuração, veja o exemplo abaixo:

`class MinhaConfiguracao extends Gnre\Configuration\Setup {`

    `public function getProxyIp() {`
        `return '192.168.1.20';`
    `}`

    `public function getProxyPass() {`
        `return 'minhaSenha';`
    `}`

    `public function getProxyPort() {`
        `return 3128;`
    `}`

`}`

Nesse exemplo bem simples de configuração de proxy definimos um
