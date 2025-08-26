# Ceni-Track
Its a website you can manage your watchlist 
<!DOCTYPE html>
<html>

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap" rel="stylesheet">
  <title>Watch List</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background-color: black;
      color: white;
      font-family: "Montserrat", sans-serif;
    }

    .add-button {
      border: 0;
      background-color: #E50914;
      color: white;
      padding: 10px 20px;
      border-radius: 20px;
      font-weight: bolder;
    }

    .top-navigation-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px;
      background-color: black;
    }

    .bottom-navigation-bar {
      display: flex;
      justify-content: space-between;
      padding: 15px 10px 10px 15px;
      position: fixed;
      bottom: 0;
      left: 0;
      width: 100%;
      background-color: black;
      z-index: 999;
    }

    .actived-page-icon {
      fill: #E50914;
    }

    .heading {
      color: white;
    }

    .main-container {
      padding: 10px 15px 100px 15px;
    }

    .heading-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .posters {
      width: 123.5px;
      height: 185.25px;
      border: solid 1px #424242;
      object-fit: cover;
      object-position: center;
      border-radius: 5px;
    }

    .overlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      justify-content: center;
      align-items: center;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.7);
      z-index: 1000;
    }

    .popup-container {
      display: none;
      flex-direction: column;
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background-color: black;
      width: 90vw;
      height: 82vh;
      padding: 40px;
      z-index: 1001;
      overflow-y: auto;
      box-shadow: 0 0 8px #E50914;
      border-radius: 20px;
    }

    .buttons-container {
      display: flex;
      justify-content: space-between;
      margin-top: 10px;
    }

    .inputs {
      height: 35px;
      border-radius: 5px;
      margin-bottom: 10px;
      border: none;
      background-color: #221f1f;
      color: white;
      padding-left: 15px;
    }

    .inputs::placeholder {
      color: #DBDBDB;
    }

    select {
      color: #DBDBDB;
      padding-left: 10px;
    }

    .heading-add-media {
      margin-bottom: 10px;
    }

    .save-button {
      background-color: #221f1f;
      border: 0px;
      color: white;
      font-weight: bolder;
      padding: 10px 50px;
      border-radius: 10px;
    }

    .cancel-button {
      background-color: #221f1f;
      border: 0px;
      color: white;
      font-weight: bolder;
      padding: 10px 25px;
      border-radius: 10px;
    }

    .watchlist-grid {
      display: grid;
      margin-top: 25px;
      grid-template-columns: repeat(3, 1fr);
      grid-column-gap: 5px;
      grid-row-gap: 5px;
    }

    .poster-wrapper {
      display: inline-block;
      position: relative;
    }

    .delete-button {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      padding: 10px;
      border-radius: 10px;
      border: solid 1px white;
      color: #FFFFFF;
      background-color: #E50914;
      font-weight: bolder;
      display: none;
    }

    .posters.dark {
      filter: brightness(0.5);
    }

    .webname {
      color: #E50914;
    }
  </style>
</head>

<body>

  <div class="overlay js-overlay"></div>
  <div class="popup-container js-popup-container">
    <h2 class="heading-add-media">Add Media</h2>
    <label>Name</label>
    <input type="text" placeholder="Movies/series/Documentry Name" class="inputs js-selected-name">
    <label>Type</label>
    <select class="inputs js-selected-type">
      <option value="Movie">Movie</option>
      <option value="Series">Series</option>
      <option value="Documentry">Documentry</option>
      <option value="Anime">Anime</option>
    </select>
    <label>Language</label>
    <input type="text" placeholder="English, German, Spanish, Korean" class="inputs js-selected-language">
    <label>Year</label>
    <input type="number" placeholder="2025" class="inputs js-selected-year">
    <label>Genres</label>
    <input type="text" placeholder="Action, Drama, Romantic" class="inputs js-selected-genres">
    <label>Notes</label>
    <input type="text" placeholder="Add your personal notes" class="inputs js-selected-notes">
    <label>Poster URL 2:3 Ratio</label>
    <input type="text" placeholder="https://example.com/poster.jpg" class="inputs js-selected-posterurl">
    <label>Add to</label>
    <select class="inputs js-selected-addTo">
      <option value="Add to watchlist">Add to watchlist</option>
      <option value="Add to watched">Add to watched</option>
    </select>
    <div class="buttons-container">
      <button class="cancel-button js-cancel-button">Cancel</button>
      <button class="save-button js-save-button">Save Media</button>
    </div>
  </div>

  <nav class="top-navigation-bar">
    <h3 class="webname">CENITRACK</h3>
    <button class="add-button js-add-button">Add +</button>
  </nav>

  <nav class="bottom-navigation-bar">
    <!-- Icons here -->
  </nav>

  <div class="main-container js-main-container">
    <div class="heading-container">
      <h2 class="heading">My WatchList</h2>
      <h4 class="heading-items-count js-watchlist-count">Items 0</h4>
    </div>
    <div class="watchlist-grid js-watchlist-grid"></div>
  </div>

  <script>
    let watchlist = [];

    // Save to localStorage
    function saveToLocalStorage() {
      localStorage.setItem('watchlist', JSON.stringify(watchlist));
    }

    // Load from localStorage
    function loadFromStorage() {
      const watchlistData = JSON.parse(localStorage.getItem('watchlist')) || [];
      watchlist.push(...watchlistData);
    }

    // Update watchlist count
    function updateCount() {
      const count = watchlist.length;
      document.querySelector('.js-watchlist-count').innerHTML = `Items ${count}`;
    }

    // Add media popup
    function addMediaToPage() {
      const addButton = document.querySelector('.js-add-button');
      const cancelButton = document.querySelector('.js-cancel-button');
      const saveButton = document.querySelector('.js-save-button');
      const overlay = document.querySelector('.js-overlay');
      const popup = document.querySelector('.js-popup-container');

      const closePopup = () => {
        overlay.style.display = 'none';
        popup.style.display = 'none';
      }

      addButton.addEventListener('click', () => {
        overlay.style.display = 'flex';
        popup.style.display = 'flex';
      });

      overlay.addEventListener('click', closePopup);
      cancelButton.addEventListener('click', closePopup);
    }

    addMediaToPage();

    // Save button click handler
    document.querySelector('.js-save-button').addEventListener('click', () => {
      const inputSelectors = [
        '.js-selected-name',
        '.js-selected-type',
        '.js-selected-language',
        '.js-selected-year',
        '.js-selected-genres',
        '.js-selected-notes',
        '.js-selected-posterurl',
        '.js-selected-addTo'
      ];

      const values = inputSelectors.map(sel => document.querySelector(sel).value);

      if (values.some(v => !v)) {
        alert('Enter All Details');
        return;
      }

      const [name, type, language, year, genres, notes, posterUrl, addTo] = values;

      const newItem = { name, type, language, year, genres, notes, posterUrl, addTo };
      watchlist.push(newItem);

      saveToLocalStorage();
      renderWatchlist();

      inputSelectors.forEach(sel => document.querySelector(sel).value = '');

      // Close popup after saving
      document.querySelector('.js-overlay').style.display = 'none';
      document.querySelector('.js-popup-container').style.display = 'none';
    });

    function renderWatchlist() {
      const grid = document.querySelector('.js-watchlist-grid');
      grid.innerHTML = '';

      watchlist.forEach(item => {
        const wrapper = document.createElement('div');
        wrapper.classList.add('poster-wrapper');

        const poster = document.createElement('img');
        poster.classList.add('posters');
        poster.src = item.posterUrl;
        poster.dataset.set = item.name;

        const deleteBtn = document.createElement('button');
        deleteBtn.classList.add('delete-button');
        deleteBtn.dataset.set = item.name;
        deleteBtn.innerText = 'Delete';
        deleteBtn.style.display = 'none';

        wrapper.appendChild(poster);
        wrapper.appendChild(deleteBtn);
        grid.appendChild(wrapper);

        // Long-press effect
        let pressTimer;
        poster.addEventListener('touchstart', () => {
          pressTimer = setTimeout(() => {
            poster.classList.add('dark');
            deleteBtn.style.display = 'block';

            setTimeout(() => {
              poster.classList.remove('dark');
              deleteBtn.style.display = 'none';
            }, 2000);
          }, 2000);
        });

        poster.addEventListener('touchend', () => clearTimeout(pressTimer));
        poster.addEventListener('touchmove', () => clearTimeout(pressTimer));

        deleteBtn.addEventListener('click', () => {
          watchlist = watchlist.filter(w => w.name !== item.name);
          saveToLocalStorage();
          renderWatchlist();
        });
      });

      updateCount();
    }

    loadFromStorage();
    renderWatchlist();
  </script>

</body>

</html>
