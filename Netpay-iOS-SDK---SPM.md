**Integración de el SDK de NetPay IOS a tu aplicación de Custom Checkout por medio del gestor de paquetes de Swift (SPM).**
<br/><br/>
<h2>1.Requerimientos</h2>
<br/>
<ul>
    <li>Netpay API public key.</li>
    <li>iOS 8 o un target de implementación superior.</li>
    <li>Xcode 12.2 o superior.</li>
    <li>Swift 5.0 o superior (Swift 5.1)</li>
</ul>
<br/>
<h2>2.Integración de SPM</h2>
<br/>
<p>Para realizar la integración debe de dirigirse al menu <b>File>Swift Packages>Add Package</b>, después se mostrará una ventana donde se deberá de pegar el siguiente link para buscar el SPM con las librerías de NetPaySDK.</p>
<br/>
<ul><li>https://github.com/netpaymx/spm-netpay-sdk</li></ul>
<br/>
<p>Posterior se tiene que seleccionar la versión  que se desea integrar, finalmente se muestra la lista de dependencias para agregar, se deberán de seleccionar las tres que se muestran.</p>
<br/>
<ul>
    <li>NetPaySDK</li>
    <li>TMXProfiling</li>
    <li>TMXProfilingConnections</li>
</ul>
<br/>
<h2>3. Construcción de formulario de cobro.</h2>
<br/>
<p>NetPay iOS SDK proporciona formularios de interfaz de usuario fáciles de usar tanto para tokenizar una tarjeta de crédito como para crear una fuente de pago que se pueda integrar fácilmente en su aplicación.</p>
<br/>
<h3>3.1 Uso de formulario de tarjeta.</h3>
<br/>
<p>Para usar el controlador en su aplicación, modifique su controlador de vista con las siguientes adiciones:</p>
<ul>
    <lo>Asignar llave pública (public key)</lo>
</ul>
