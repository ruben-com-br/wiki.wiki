Sleep, pausar a execução no JS

function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}