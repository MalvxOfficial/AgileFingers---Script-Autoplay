# AgileFingers - Script Autoplay (Absolute Mode) 🚀

Um script de automação de alta performance para o site AgileFingers, garantindo sincronia total com o DOM e uma velocidade de digitação agressiva.

---

## 📋 Compatibilidade
O script possui um sistema de segurança que valida a página antes de iniciar. Ele só funcionará nas seguintes URLs:
* `https://agilefingers.com/*/teste/*` (Onde `*` representa qualquer idioma ou tarefa).

**Exemplos válidos:**
* `https://agilefingers.com/pt/teste/tarefa-texto-1`
* `https://agilefingers.com/pt/teste/tarefa-palavras-aleatorias`

---

## 🛠️ Como Instalar e Usar

1. Acesse a página de testes: [agilefingers.com/pt/teste](https://agilefingers.com/pt/teste).
2. Pressione `F12` (ou `Ctrl+Shift+I`) para abrir o **Console**.
3. Copie o código abaixo na íntegra.
4. Cole no console e pressione `Enter`.

---

## 💻 Script (Copiar Abaixo)

```javascript
(function agileFingersAbsolute() {
    if (window.__afRunning) { console.log("⏸️ Já está rodando. Para parar: window.__afStop = true"); return; }
    const onSite = /^https?:\/\/([a-z0-9-]+\.)?agilefingers\.com\//i.test(location.href);
    if (!onSite) { console.warn("Este script é para o AgileFingers (agilefingers.com)."); return; }

    const target = document.querySelector('input.inserted-text')
        || document.querySelector('.model-text-rows input')
        || document.querySelector('input[type="text"]');
    if (!target) { console.error("❌ Campo de digitação não encontrado nesta página."); return; }

    window.__afRunning = true;
    window.__afStop = false;
    console.log("🚀 MODO ABSOLUTE: ativo em " + location.pathname + " (parar: window.__afStop = true)");

    const nativeSetter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value')?.set;

    function getNextChar() {
        const el = document.querySelector('.af-typing-cursor-target')   // DOM atual
            || document.querySelector('.first-letter')                  // fallback antigo
            || document.querySelector('.current-letter');
        if (!el) return null;
        let char = el.innerText;
        if (char === "" || char === "\u00A0" || char === "\n" || char === "\r") char = " ";
        if (char.length > 1) char = char.charAt(0);
        return char;
    }

    function injectChar(char) {
        target.focus();
        if (nativeSetter) {
            nativeSetter.call(target, (target.value || "") + char);
            target.dispatchEvent(new InputEvent('input', { data: char, bubbles: true, inputType: 'insertText', composed: true }));
        } else {
            const keyOpts = { key: char, keyCode: char.charCodeAt(0), which: char.charCodeAt(0), bubbles: true };
            target.dispatchEvent(new KeyboardEvent('keydown', keyOpts));
            document.execCommand('insertText', false, char);
            target.dispatchEvent(new InputEvent('input', { data: char, bubbles: true }));
            target.dispatchEvent(new KeyboardEvent('keyup', keyOpts));
        }
    }

    function type() {
        if (window.__afStop) { window.__afRunning = false; console.log("⏹️ Parado."); return; }
        const char = getNextChar();
        if (char) { injectChar(char); setTimeout(type, 10); }
        else { setTimeout(type, 30); } // aguarda DOM / troca de tela / fim
    }

    type();
})();
