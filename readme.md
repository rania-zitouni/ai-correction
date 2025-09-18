.grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
gap: 16px;
align-items: start;
}
<div id="app" class="grid"></div>

<script>
function Card(title, price, features) {
var container = document.createElement('div');
container.className = 'pricing';

var heading = document.createElement('h2');
heading.className = 'title';
heading.textContent = title;
container.appendChild(heading);

var priceEl = document.createElement('p');
priceEl.className = 'price';
priceEl.textContent = price;
container.appendChild(priceEl);

var list = document.createElement('ul');
list.className = 'features';

if (Array.isArray(features)) {
for (var i = 0; i < features.length; i++) {
var li = document.createElement('li');
li.textContent = features[i];
list.appendChild(li);
}
}

container.appendChild(list);
var button = document.createElement('button');
button.className = 'btn';
button.type = 'button';
button.textContent = 'Start Trial';
container.appendChild(button);

return container;
}

var app = document.getElementById('app');
if (app) {
var cards = [
Card('Basic Plan', '$9.99 /month', ['1 GB Storage', 'Basic Support', 'All Core Features']),
Card('Pro Plan', '$19.99 /month', ['10 GB Storage', 'Priority Support', 'Advanced Features'])
];
for (var c = 0; c < cards.length; c++) {
app.appendChild(cards[c]);
}
}
</script>