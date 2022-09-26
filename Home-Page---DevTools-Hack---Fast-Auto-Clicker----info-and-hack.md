Welcome to the cookie-clicker-hacks-kristheamazing2 wiki!
Name your factory name saysopensesame and on the left of your screen there will be a button with a green cookie
press that and the hacks will come up.


https://fictionhorizon.com/wp-content/uploads/2022/08/cookie-clicker-dev.jpg


Fast Auto Clicker - Amazing

var autoclicker = setInterval(function(){
  try {
    Game.lastClick -= 1000;
    document.getElementById('bigCookie').click();
  } catch (err) {
    console.error('Stopping auto clicker');
    clearInterval(autoclicker);
  }
}, 1);

