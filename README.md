# uyani-saatimŞimdi "Yeni dosya oluştur" yazan yere bas.  

Açılacak, en üste dosya adı yaz: index.html  

Altındaki büyük kutuya şunu yapıştır:  

<!DOCTYPE html>  
<html>  
<body>  
<h1>Uyandım saat: <span id="saat"></span></h1>  
<button onclick="kalktım()">Kalktım</button>  

<script>  
function kalktım() {  
var şimdi = new Date();  
document.getElementById("saat").innerHTML =  
şimdi.getHours() + ':' + (şimdi.getMinutes()<10?'0':'') + şimdi.getMinutes();  
}  
</script>  
</body>  
</html>  

Yapıştırdın mı?
