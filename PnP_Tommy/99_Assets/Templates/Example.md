<%*
const name = await tp.system.prompt("Name des Volkes?");
const kurz = await tp.system.prompt("Kurzbeschreibung (1-2 Sätze)?");
const bild = await tp.system.prompt("Bildpfad (z.B. assets/bilder/elfen.png) oder leer?");
const region = await tp.system.prompt("Herkunft/Region?");

tR += `---\n`;
tR += `type: volk\n`;
tR += `name: "${name}"\n`;
tR += `kurz: "${kurz}"\n`;
tR += `region: "${region}"\n`;
tR += `bild: "${bild}"\n`;
tR += `---\n\n`;

tR += `# ${name}\n\n`;

if (bild && bild.trim()) {
  tR += `![[${bild}]]\n\n`;
}

tR += `## Kurzbeschreibung\n${kurz}\n\n`;
tR += `## Kultur & Werte\n- \n\n`;
tR += `## Aussehen\n- \n\n`;
tR += `## Gesellschaft\n- \n\n`;
tR += `## Beziehungen\n- \n\n`;
%>
