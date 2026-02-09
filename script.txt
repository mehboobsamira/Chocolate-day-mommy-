const slides=document.querySelectorAll('.slide');let current=0;
function nextSlide(){slides[current].classList.remove('active');current=(current+1)%slides.length;slides[current].classList.add('active');}
document.addEventListener('click',nextSlide);
let startY=0;
document.addEventListener('touchstart',e=>startY=e.touches[0].clientY);
document.addEventListener('touchend',e=>{if(startY-e.changedTouches[0].clientY>40)nextSlide();});
