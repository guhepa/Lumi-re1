<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumière - Escola de Artes</title>
    <style>
        /* ===== Paleta e Tipografia ===== */
        :root {
            --amarelo-pastel: #d4b26d;
            --preto: #1c1c1c;
            --branco: #ffffff;
        }

        body {
            margin: 0;
            font-family: "Segoe UI", Arial, sans-serif;
            background-color: var(--branco);
            color: var(--preto);
            line-height: 1.6;
        }

        h1, h2, h3 {
            font-family: 'Georgia', serif;
            color: var(--preto);
        }

        /* ===== Cabeçalho ===== */
        header {
            text-align: center;
            padding: 20px;
            background-color: var(--branco);
            border-bottom: 2px solid var(--amarelo-pastel);
        }

        header img {
            max-width: 150px;
            margin-bottom: 10px;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            text-decoration: none;
            color: var(--preto);
            font-weight: bold;
            margin: 0 15px;
        }

        nav a:hover {
            color: var(--amarelo-pastel);
        }

        /* ===== Seções ===== */
        section {
            padding: 50px 20px;
            max-width: 1100px;
            margin: auto;
        }

        .intro {
            text-align: center;
        }

        .intro h1 {
            font-size: 2.5rem;
            margin-bottom: 15px;
        }

        .intro p {
            font-size: 1.2rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background-color: var(--branco);
            border: 1px solid #ddd;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: scale(1.02);
        }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .card h3 {
            padding: 15px;
            color: var(--amarelo-pastel);
        }

        .card p {
            padding: 0 15px 20px;
            font-size: 0.95rem;
        }

        /* ===== Formulário ===== */
        .form-section {
            background-color: var(--amarelo-pastel);
            color: var(--branco);
            padding: 40px 20px;
            text-align: center;
        }

        .form-section h2 {
            margin-bottom: 20px;
        }

        form {
            max-width: 500px;
            margin: auto;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        input, select, textarea, button {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
        }

        input, select, textarea {
            background: #fff8ec;
        }

        button {
            background: var(--preto);
            color: var(--branco);
            cursor: pointer;
        }

        button:hover {
            background: #333;
        }

        /* ===== Rodapé ===== */
        footer {
            background-color: var(--preto);
            color: var(--branco);
            text-align: center;
            padding: 15px;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <!-- ===== Cabeçalho ===== -->
    <header>
        <img src="logo.png" alt="Logo Lumière">
        <nav>
            <a href="#sobre">Sobre</a>
            <a href="#cursos">Cursos</a>
            <a href="#inscricao">Inscreva-se</a>
            <a href="#contato">Contato</a>
        </nav>
    </header>

    <!-- ===== Introdução ===== -->
    <section class="intro" id="sobre">
        <h1>Bem-vindo à Lumière</h1>
        <p>Uma escola de artes dedicada a transformar vidas através da dança, música, teatro e artes plásticas. Nossa missão é tornar a cultura acessível e inspirar talentos.</p>
    </section>

    <!-- ===== Cursos ===== -->
    <section id="cursos">
        <h2 style="text-align:center;">Nossos Cursos</h2>
        <div class="grid">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1508804185872-d7badad00f7d" alt="Dança">
                <h3>Dança</h3>
                <p>Do ballet clássico ao street dance, descubra a arte do movimento com nossos professores especializados.</p>
            </div>
            <div class="card">
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumière - Escola de Artes</title>
    <style>
        /* ===== Paleta e Tipografia ===== */
        :root {
            --amarelo-pastel: #d4b26d;
            --preto: #1c1c1c;
            --branco: #ffffff;
        }

        body {
            margin: 0;
            font-family: "Segoe UI", Arial, sans-serif;
            background-color: var(--branco);
            color: var(--preto);
            line-height: 1.6;
        }

        h1, h2, h3 {
            font-family: 'Georgia', serif;
            color: var(--preto);
        }

        /* ===== Cabeçalho ===== */
        header {
            text-align: center;
            padding: 20px;
            background-color: var(--branco);
            border-bottom: 2px solid var(--amarelo-pastel);
        }

        header img {
            max-width: 150px;
            margin-bottom: 10px;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            text-decoration: none;
            color: var(--preto);
            font-weight: bold;
            margin: 0 15px;
        }

        nav a:hover {
            color: var(--amarelo-pastel);
        }

        /* ===== Seções ===== */
        section {
            padding: 50px 20px;
            max-width: 1100px;
            margin: auto;
        }

        .intro {
            text-align: center;
        }

        .intro h1 {
            font-size: 2.5rem;
            margin-bottom: 15px;
        }

        .intro p {
            font-size: 1.2rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background-color: var(--branco);
            border: 1px solid #ddd;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: scale(1.02);
        }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .card h3 {
            padding: 15px;
            color: var(--amarelo-pastel);
        }

        .card p {
            padding: 0 15px 20px;
            font-size: 0.95rem;
        }

        /* ===== Formulário ===== */
        .form-section {
            background-color: var(--amarelo-pastel);
            color: var(--branco);
            padding: 40px 20px;
            text-align: center;
        }

        .form-section h2 {
            margin-bottom: 20px;
        }

        form {
            max-width: 500px;
            margin: auto;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        input, select, textarea, button {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
        }

        input, select, textarea {
            background: #fff8ec;
        }

        button {
            background: var(--preto);
            color: var(--branco);
            cursor: pointer;
        }

        button:hover {
            background: #333;
        }

        /* ===== Rodapé ===== */
        footer {
            background-color: var(--preto);
            color: var(--branco);
            text-align: center;
            padding: 15px;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <!-- ===== Cabeçalho ===== -->
    <header>
        <img src="logo.png" alt="Logo Lumière">
        <nav>
            <a href="#sobre">Sobre</a>
            <a href="#cursos">Cursos</a>
            <a href="#inscricao">Inscreva-se</a>
            <a href="#contato">Contato</a>
        </nav>
    </header>

    <!-- ===== Introdução ===== -->
    <section class="intro" id="sobre">
        <h1>Bem-vindo à Lumière</h1>
        <p>Uma escola de artes dedicada a transformar vidas através da dança, música, teatro e artes plásticas. Nossa missão é tornar a cultura acessível e inspirar talentos.</p>
    </section>

    <!-- ===== Cursos ===== -->
    <section id="cursos">
        <h2 style="text-align:center;">Nossos Cursos</h2>
        <div class="grid">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1508804185872-d7badad00f7d" alt="Dança">
                <h3>Dança</h3>
                <p>Do ballet clássico ao street dance, descubra a arte do movimento com nossos professores especializados.</p>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4" alt="Música">
                <h3>Música</h3>
                <p>Aulas de instrumentos, canto e teoria musical para todos os níveis e idades.</p>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Teatro">
                <h3>Teatro</h3>
                <p>Desenvolva suas habilidades de interpretação, improviso e expressão corporal.</p>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1504457046783-70c8d9f4b9af" alt="Artes Plásticas">
                <h3>Artes Plásticas</h3>
                <p>Explore pintura, escultura e outras formas de expressão visual.</p>
            </div>
        </div>
    </section>

    <!-- ===== Formulário ===== -->
    <section class="form-section" id="inscricao">
        <h2>Inscreva-se na Lumière</h2>
        <form>
            <label for="nome">Nome Completo</label>
            <input type="text" id="nome" name="nome" required>

            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" required>

            <label for="curso">Curso de Interesse</label>
            <select id="curso" name="curso">
                <option value="dança">Dança</option>
                <option value="musica">Música</option>
                <option value="teatro">Teatro</option>
                <option value="artes">Artes Plásticas</option>
            </select>

            <label for="mensagem">Mensagem</label>
            <textarea id="mensagem" name="mensagem" rows="4"></textarea>

            <button type="submit">Enviar Inscrição</button>
        </form>
    </section>

    <!-- ===== Contato ===== -->
    <section id="contato">
        <h2 style="text-align:center;">Contato</h2>
        <p style="text-align:center;">📍 Endereço: Centro de São Paulo - SP<br>📧 Email: contato@lumiere.com.br<br>📞 Telefone: (11) 99999-9999</p>
    </section>

    <!-- ===== Rodapé ===== -->
    <footer>
        &copy; 2025 Lumière - Todos os direitos reservados.
    </footer>

</body>
</html>                <img src="https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4" alt="Música">
                <h3>Música</h3>
                <p>Aulas de instrumentos, canto e teoria musical para todos os níveis e idades.</p>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Teatro">
                <h3>Teatro</h3>
                <p>Desenvolva suas habilidades de interpretação, improviso e expressão corporal.</p>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1504457046783-70c8d9f4b9af" alt="Artes Plásticas">
                <h3>Artes Plásticas</h3>
                <p>Explore pintura, escultura e outras formas de expressão visual.</p>
            </div>
        </div>
    </section>

    <!-- ===== Formulário ===== -->
    <section class="form-section" id="inscricao">
        <h2>Inscreva-se na Lumière</h2>
        <form>
            <label for="nome">Nome Completo</label>
            <input type="text" id="nome" name="nome" required>

            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" required>

            <label for="curso">Curso de Interesse</label>
            <select id="curso" name="curso">
                <option value="dança">Dança</option>
                <option value="musica">Música</option>
                <option value="teatro">Teatro</option>
                <option value="artes">Artes Plásticas</option>
            </select>

            <label for="mensagem">Mensagem</label>
            <textarea id="mensagem" name="mensagem" rows="4"></textarea>

            <button type="submit">Enviar Inscrição</button>
        </form>
    </section>

    <!-- ===== Contato ===== -->
    <section id="contato">
        <h2 style="text-align:center;">Contato</h2>
        <p style="text-align:center;">📍 Endereço: Centro de São Paulo - SP<br>📧 Email: contato@lumiere.com.br<br>📞 Telefone: (11) 99999-9999</p>
    </section>

    <!-- ===== Rodapé ===== -->
    <footer>
        &copy; 2025 Lumière - Todos os direitos reservados.
    </footer>

</body>
</html>
