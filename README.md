<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trivia: Feliz Navidad - José Feliciano</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top, #1b4332, #081c15);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-x: hidden;
      position: relative;
    }

    /* Nieve animada */
    .snowflake {
      position: fixed;
      top: -10px;
      color: rgba(255, 255, 255, 0.75);
      user-select: none;
      pointer-events: none;
      animation: fall linear infinite;
      z-index: 0;
    }

    @keyframes fall {
      to {
        transform: translateY(105vh);
      }
    }

    .card {
      position: relative;
      z-index: 1;
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 24px;
      max-width: 540px;
      width: 100%;
      padding: 32px 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      text-align: center;
    }

    .badge {
      display: inline-block;
      background: #d62828;
      color: #fff;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 1px;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 14px;
      box-shadow: 0 4px 12px rgba(214, 40, 40, 0.4);
    }

    h1 {
      font-size: 1.85rem;
      margin-bottom: 8px;
      color: #ffd166;
    }

    .subtitle {
      font-size: 0.98rem;
      color: #d8f3dc;
      margin-bottom: 24px;
    }

    .progress-bar {
      width: 100%;
      height: 8px;
      background: rgba(255, 255, 255, 0.15);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 24px;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #ffd166, #ef476f);
      transition: width 0.35s ease;
    }

    .question-text {
      font-size: 1.25rem;
      font-weight: 600;
      line-height: 1.45;
      margin-bottom: 22px;
      color: #ffffff;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .option-btn {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #fff;
      padding: 14px 18px;
      border-radius: 14px;
      font-size: 1rem;
      font-weight: 500;
      cursor: pointer;
      text-align: left;
      transition: all 0.2s ease;
    }

    .option-btn:hover:not(:disabled) {
      background: rgba(255, 255, 255, 0.2);
      transform: translateY(-2px);
    }

    .option-btn.correct {
      background: #2b9348;
      border-color: #80ed99;
      color: #fff;
      font-weight: 700;
    }

    .option-btn.wrong {
      background: #c1121f;
      border-color: #ffccd5;
      opacity: 0.9;
    }

    .option-btn:disabled {
      cursor: default;
    }

    .feedback {
      margin-top: 20px;
      padding: 14px 16
