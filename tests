<?php
// Данные базы знаний
$knowledgeBase = [
    "Тема 1" => [
        "Подтема 1.1" => "Некий текст, привязанный к Подтеме 1.1",
        "Подтема 1.2" => "Некий текст, привязанный к Подтеме 1.2",
        "Подтема 1.3" => "Некий текст, привязанный к Подтеме 1.3"
    ],
    "Тема 2" => [
        "Подтема 2.1" => "Некий текст, привязанный к Подтеме 2.1",
        "Подтема 2.2" => "Некий текст, привязанный к Подтеме 2.2",
        "Подтема 2.3" => "Некий текст, привязанный к Подтеме 2.3"
    ]
];
?>
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>База знаний</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        }
        .container {
            display: flex;
            height: 100vh;
        }
        .column {
            flex: 0 0 250px;
            border-right: 1px solid #ccc;
            padding: 10px;
            box-sizing: border-box;
        }
        .content {
            flex: 1;
            padding: 10px;
            box-sizing: border-box;
        }
        h3 {
            margin: 0 0 10px 0;
            font-size: 18px;
            border-bottom: 1px solid #ccc;
            padding-bottom: 5px;
        }
        .item {
            padding: 5px;
            cursor: pointer;
        }
        .item:hover {
            background-color: #f0f0f0;
        }
        .selected {
            background-color: yellow;
        }
        .numbered {
            font-weight: bold;
        }
        .sub-item {
            padding-left: 15px;
        }
    </style>
</head>
<body>

<div class="container">
    <!-- Колонка Тем -->
    <div class="column" id="themes">
        <h3>1. Тема</h3>
        <?php
        $themeIndex = 1;
        foreach ($knowledgeBase as $theme => $subthemes): ?>
            <div class="item numbered" data-theme="<?= htmlspecialchars($theme) ?>">
                <?= $themeIndex . ". " . htmlspecialchars($theme) ?>
            </div>
            <?php $themeIndex++; ?>
        <?php endforeach; ?>
    </div>

    <!-- Колонка Подтем -->
    <div class="column" id="subthemes">
        <h3>2. Подтема</h3>
    </div>

    <!-- Колонка Содержания -->
    <div class="content">
        <h3>3. Содержание</h3>
        <div id="content-text"></div>
    </div>
</div>

<script>
    const data = <?php echo json_encode($knowledgeBase, JSON_UNESCAPED_UNICODE); ?>;
    const themesContainer = document.getElementById('themes');
    const subthemesContainer = document.getElementById('subthemes');
    const contentText = document.getElementById('content-text');

    let selectedTheme = "Тема 1";
    let selectedSubtheme = "Подтема 1.1";

    function renderThemes() {
        [...themesContainer.querySelectorAll('.item')].forEach(el => {
            el.classList.toggle('selected', el.dataset.theme === selectedTheme);
        });
    }

    function renderSubthemes() {
        subthemesContainer.innerHTML = "<h3>2. Подтема</h3>";
        let index = 1;
        Object.keys(data[selectedTheme]).forEach(sub => {
            const div = document.createElement('div');
            div.className = 'item sub-item';
            div.textContent = `2.${index} ${sub}`;
            div.dataset.subtheme = sub;
            if (sub === selectedSubtheme) div.classList.add('selected');
            div.addEventListener('click', () => {
                selectedSubtheme = sub;
                renderSubthemes();
                renderContent();
            });
            subthemesContainer.appendChild(div);
            index++;
        });
    }

    function renderContent() {
        const subNumber = selectedSubtheme.match(/\d\.\d/)[0]; // Извлекаем X.Y
        contentText.textContent = `Некий текст, привязанный к Подтеме ${subNumber}`;
    }

    themesContainer.addEventListener('click', e => {
        if (e.target.classList.contains('item')) {
            selectedTheme = e.target.dataset.theme;
            selectedSubtheme = Object.keys(data[selectedTheme])[0];
            renderThemes();
            renderSubthemes();
            renderContent();
        }
    });

    // Стартовое состояние
    renderThemes();
    renderSubthemes();
    renderContent();
</script>

</body>
</html>
