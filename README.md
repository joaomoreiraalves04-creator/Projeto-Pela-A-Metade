# Projeto-Pela-A-Metade

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Segurança Digital para Idosos</title>
  <style>
    /* Reset e Acessibilidade */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f4f6f9;
      color: #1a1a1a;
      font-size: 20px;
      line-height: 1.6;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 20px;
    }

    /* Banner Inicial */
    .banner {
      background-color: #004085;
      color: #ffffff;
      padding: 40px 20px;
      text-align: center;
      border-bottom: 5px solid #002752;
    }

    .banner h1 {
      font-size: 32px;
      margin-bottom: 15px;
    }

    .banner p {
      font-size: 22px;
      margin-bottom: 25px;
    }

    /* Botões */
    .btn {
      display: inline-block;
      font-size: 22px;
      font-weight: bold;
      padding: 15px 30px;
      border-radius: 8px;
      cursor: pointer;
      text-decoration: none;
      text-align: center;
      border: none;
    }

    .btn-ajuda {
      background-color: #ffc107;
      color: #000000;
      border: 2px solid #b38600;
    }

    .btn-ajuda:hover {
      background-color: #e0a800;
    }

    /* Seções e Cards */
    .card {
      background-color: #ffffff;
      border: 2px solid #cccccc;
      border-radius: 10px;
      padding: 25px;
      margin-top: 25px;
    }

    .card h2 {
      color: #004085;
      font-size: 26px;
      margin-bottom: 15px;
      border-bottom: 2px solid #e9ecef;
      padding-bottom: 8px;
    }

    .card-alerta {
      border-left: 8px solid #dc3545;
    }

    .card-alerta h2 {
      color: #c82333;
    }

    ul, ol {
      padding-left: 30px;
    }

    li {
      margin-bottom: 15px;
    }

    /* Modal com CSS Puro */
    .modal-state {
      display: none;
    }

    .modal-fundo {
      display: none;
      position: fixed;
      z-index: 1000;
      left: 0;
      top: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.8);
    }

    .modal-conteudo {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background-color: #ffffff;
      padding: 30px;
      border-radius: 12px;
      width: 90%;
      max-width: 600px;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
      text-align: center;
    }

    .modal-conteudo h2 {
      color: #004085;
      margin-bottom: 15px;
    }

    .modal-conte
