<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inscripció a un curs online</title>
    <meta name="description" content="Incripció a un curs de ciberseguretat" />
    <link rel="icon" href="../recursos/001.jpg" />
</head>
<body>
    <header>
        <figure>
            <img src="../recursos/021_CursCiberseguretat.png" alt="Curs ciberseguretat" width="150">
        </figure>
        <h1>Inscripció al Curs de Ciberseguretat</h1>
    </header>
    <form action="./Inscripcio_curs_ciberseguretat.php" method="GET">
        <fieldset>
            <legend>Formulari Empresa AuraTech Solutions S.L.</legend>
            <label for="NomComplet">Nom complet:</label>
            <input type="text" id="NomComplet" name="NomComplet" placeholder="Ex: Marc Ribas Soler" minlength="7" maxlength="50" required>
            <br><br>
            <label for="email">Correu electrònic:</label>
            <input type="email" id="email" name="email" placeholder="marc.ribas@exemple.cat" required>
            <br><br>
            <label for="telefon">Telèfon:</label>
            <input type="tel" id="telefon" name="telefon" pattern="[6-7]{1}[0-9]{8}" required>
            <br><br>
            <label for="data_naixement">Data de naixement:</label>
            <input type="date" id="data_naixement" name="data_naixement" required>
            <br><br>
        </fieldset>
        <br>
        <fieldset>
            <legend>Cursos i nivell</legend>
            <label for="cursos">Cursos a escollir:</label>
            <select multiple name="cursos" id="cursos">
                <optgroup label="Programació bàsica">
                    <option value="python">Python</option>
                    <option value="html/css">Html/CSS</option>
                    <option value="sql">SQL</option>
                </optgroup>
                <optgroup label="Administració de Sistemes">
                    <option value="intranet">Intranet</option>
                    <option value="internet">Internet</option>
                    <option value="extranet">Extranet</option>
                </optgroup>
                <optgroup label="Desenvolupament de videojocs">
                    <option value="artconceptual">Art conceptual</option>
                    <option value="animacio3D">Animació 3D</option>
                    <option value="gamificacio">Gamificació</option>
                </optgroup>
                <optgroup label="Desenvolupament Web">
                    <option value="implantació">Implantació</option>
                    <option value="deteccioerrors">Detecció d'errors</option>
                    <option value="manteniment">Manteniment</option>
                </optgroup>
            </select>
            <br><br>
            <label>Nivell:</label>
            <input type="radio" id="novell" name="mode" value="1" required>
            <label for="novell">Novell</label>
            <input type="radio" id="intermedi" name="mode" value="2">
            <label for="intermedi">Intermedi</label>
            <input type="radio" id="avancat" name="mode" value="3">
            <label for="avancat">Avançat</label>
            <br><br>
        </fieldset>
        <br>
        <fieldset>
            <legend>Interessos i preferències</legend>
            <label>Interessos a tenir en compte:</label>
            <input type="checkbox" id="projectes_practics" name="projectes_practics" value="projectes_practics">
            <label for="projectes_practics">Projectes pràctics</label>
            <input type="checkbox" id="tutories_online" name="tutories_online" value="tutories_online">
            <label for="tutories_online">Tutories online</label>
            <input type="checkbox" id="certificats" name="certificats" value="certificats">
            <label for="certificats">Certificats</label>
            <br><br>
            <label for="descripcio">Breu explicació:</label><br>
            <textarea id="descripcio" name="descripcio" rows="4" cols="50" minlength="15" maxlength="100" placeholder="Explica per què vols realitzar el curs o els cursos escollits..." required></textarea>
            <br><br>
            <label for="llocs_treball">Lloc de treball d'interès:</label>
            <input list="llocs_treball" id="treball" name="llocs_treball" placeholder="ciberseguretat, DevOps,..." required>
            <datalist id="llocs_treball">
                <option value="ciberseguretat"></option>
                <option value="devops"></option>
                <option value="frontend"></option>
                <option value="backend"></option>
                <option value="altres"></option>
            </datalist>
            <br><br>
        </fieldset>
        <br>
        <fieldset>
            <legend>Documentació i condicions</legend>
            <label for="cv_pdf">Documentació (PDF):</label>
            <input type="file" id="cv_pdf" name="cv_pdf" accept=".pdf">
            <br><br>
            <input type="checkbox" id="accepta_condicions" name="accepta_condicions" required>
            <label for="accepta_condicions">Accepto les condicions per realitzar el curs</label>
            <br><br>
        </fieldset>
        <br>
        <button type="submit">Enviar formulari</button>
        <button type="reset">Reiniciar</button>
    </form>
</body>
</html>