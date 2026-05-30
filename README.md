# galsen-livre<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galsen Livre - Littérature Sénégalaise</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="container">
            <div class="logo">📚 Galsen Livre</div>
            <ul class="nav-links">
                <li><a href="#accueil">Accueil</a></li>
                <li><a href="#livres">Livres</a></li>
                <li><a href="#auteurs">Auteurs</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="hero" id="accueil">
        <div class="hero-content">
            <h1>Galsen Livre</h1>
            <p>Découvrez la richesse de la littérature sénégalaise</p>
            <button class="cta-button" onclick="document.getElementById('livres').scrollIntoView()">Explorer les livres</button>
        </div>
    </header>

    <!-- Books Section -->
    <section class="livres-section" id="livres">
        <div class="container">
            <h2>Livres Sénégalais</h2>
            
            <!-- Search and Filter -->
            <div class="search-bar">
                <input type="text" id="searchInput" placeholder="Rechercher un livre ou un auteur..." onkeyup="filterLivres()">
                <select id="categoryFilter" onchange="filterLivres()">
                    <option value="">Tous les genres</option>
                    <option value="roman">Roman</option>
                    <option value="poesie">Poésie</option>
                    <option value="essai">Essai</option>
                    <option value="nouvelle">Nouvelle</option>
                </select>
            </div>

            <!-- Books Grid -->
            <div class="books-grid" id="booksGrid">
                <!-- Les livres seront chargés dynamiquement -->
            </div>
        </div>
    </section>

    <!-- Authors Section -->
    <section class="auteurs-section" id="auteurs">
        <div class="container">
            <h2>Auteurs Sénégalais</h2>
            <div class="authors-grid" id="authorsGrid">
                <!-- Les auteurs seront chargés dynamiquement -->
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer" id="contact">
        <div class="container">
            <p>&copy; 2026 Galsen Livre - Célébration de la littérature sénégalaise</p>
            <div class="social-links">
                <a href="#" title="Twitter">🐦</a>
                <a href="#" title="Facebook">📘</a>
                <a href="#" title="Instagram">📷</a>
            </div>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
