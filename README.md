# Loadz
});
btnTap.addEventListener("click", () => {
if (score >= tapCost()) {
score -= tapCost();
tapPower += 1;
tg?.HapticFeedback?.notificationOccurred("success");
updateUI();
}
});
btnAuto.addEventListener("click", () => {
if (score >= autoCost()) {
score -= autoCost();
autoRate += 1;
tg?.HapticFeedback?.notificationOccurred("success");
updateUI();
}
});
btnDaily.addEventListener("click", () => {
if (Date.now() - lastDaily > 86400000) {
score += 250;
lastDaily = Date.now();
tg?.HapticFeedback?.notificationOccurred("success");
updateUI();
}
});
setInterval(() => {
if (autoRate > 0) score += autoRate;
if (energy < maxEnergy) energy += 1;
updateUI();
}, 1000);
updateUI();