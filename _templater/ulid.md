<%*
function generateUlid() {
    const ENCODING = "0123456789ABCDEFGHJKMNPQRSTVWXYZ";
    const ENCODING_LEN = ENCODING.length;

    let timeStr = "";
    let now = Date.now();
    for (let i = 10; i > 0; i--) {
        const mod = now % ENCODING_LEN;
        timeStr = ENCODING.charAt(mod) + timeStr;
        now = (now - mod) / ENCODING_LEN;
    }

    let randStr = "";
    const randomValues = new Uint8Array(16);
    window.crypto.getRandomValues(randomValues);
    for (let i = 0; i < 16; i++) {
        randStr += ENCODING.charAt(randomValues[i] % ENCODING_LEN);
    }

    return timeStr + randStr;
}

const id = generateUlid();

const pointerPath = `pointer/${id}.md`;
await app.vault.create(pointerPath, ``);

await navigator.clipboard.writeText(id);
new Notice(`Created: ${pointerPath}`);

const target = tp.config.target_file;
if (target?.basename.startsWith("Untitled")) {
    setTimeout(() => app.vault.delete(target), 100);
}
%>