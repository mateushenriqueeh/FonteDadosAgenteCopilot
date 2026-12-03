
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            color: #333333;
            background-color: #f4f6f8;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 850px;
            margin: auto;
            background-color: #ffffff;
            padding: 30px;
            border-radius: 8px;
        }

        h1 {
            color: #1f4e78;
            font-size: 22px;
            text-align: center;
            margin-bottom: 8px;
        }

        .periodo {
            text-align: center;
            color: #666666;
            margin-bottom: 30px;
            font-size: 14px;
        }

        h2 {
            color: #1f4e78;
            font-size: 17px;
            border-bottom: 2px solid #1f4e78;
            padding-bottom: 8px;
            margin-top: 30px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th {
            background-color: #1f4e78;
            color: #ffffff;
            text-align: left;
            padding: 12px;
            font-size: 13px;
        }

        td {
            padding: 11px 12px;
            border-bottom: 1px solid #dddddd;
            font-size: 13px;
        }

        tr:nth-child(even) {
            background-color: #f5f7fa;
        }

        .quantidade {
            text-align: center;
            font-weight: bold;
        }

        .positivo {
            color: #c62828;
            font-weight: bold;
        }

        .pendente {
            color: #e69500;
            font-weight: bold;
        }

        .resumo td:first-child {
            width: 75%;
        }

        .sorteio {
            background-color: #f5f7fa;
            padding: 15px;
            border-left: 4px solid #1f4e78;
            margin-top: 15px;
            font-size: 14px;
            line-height: 1.8;
        }

        .rodape {
            margin-top: 30px;
            padding-top: 15px;
            border-top: 1px solid #dddddd;
            color: #777777;
            font-size: 11px;
            text-align: center;
        }
    </style>
</head>

<body>
<div class="container">

    <h1>RELATÓRIO DE CONTROLE DE EXAMES TOXICOLÓGICOS</h1>

    <div class="periodo">
        <strong>Mês/Ano:</strong> Novembro/2026
    </div>

    <h2>1. Resumo</h2>

    <table class="resumo">
        <thead>
            <tr>
                <th>Indicador</th>
                <th style="text-align:center;">Quantidade</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Total de motoristas cadastrados</td>
                <td class="quantidade">967</td>
            </tr>
            <tr>
                <td>Motoristas aptos para sorteio</td>
                <td class="quantidade">41</td>
            </tr>
            <tr>
                <td>Motoristas inaptos</td>
                <td class="quantidade">79</td>
            </tr>
            <tr>
                <td>Motoristas sorteados no mês</td>
                <td class="quantidade">30</td>
            </tr>
            <tr>
                <td>Exames realizados</td>
                <td class="quantidade">25</td>
            </tr>
            <tr>
                <td>Exames pendentes</td>
                <td class="quantidade pendente">5</td>
            </tr>
            <tr>
                <td>Resultados positivos</td>
                <td class="quantidade positivo">1</td>
            </tr>
        </tbody>
    </table>

    <h2>2. Sorteio Realizado</h2>

    <div class="sorteio">
        <strong>Data do sorteio:</strong> 04/11/2026<br>
        <strong>Quantidade de motoristas sorteados:</strong> 30 motoristas
    </div>

    <h2>3. Resultados dos Exames</h2>

    <table>
        <thead>
            <tr>
                <th>Descrição</th>
                <th style="text-align:center;">Quantidade</th>
                <th style="text-align:center;">Evidência</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Exames realizados</td>
                <td class="quantidade">25</td>
                <td style="text-align:center;">-</td>
            </tr>
            <tr>
                <td>Exames pendentes</td>
                <td class="quantidade pendente">5</td>
                <td style="text-align:center;">-</td>
            </tr>
            <tr>
                <td>Resultados negativos</td>
                <td class="quantidade">24</td>
                <td style="text-align:center;">-</td>
            </tr>
            <tr>
                <td>Resultados positivos</td>
                <td class="quantidade positivo">1</td>
                <td style="text-align:center;">-</td>
            </tr>
        </tbody>
    </table>

    <div class="rodape">
        Relatório de Controle de Exames Toxicológicos - Novembro/2026
    </div>

</div>
</body>
</html>
