<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" href="jlert.css">
    <link rel="stylesheet" href="index.css">
    <title>JLert JS</title>
</head>

<body>
    <div class="container-page">
        <header>
            <h2>JLert JS</h2>
        </header>
        <div class="container-panels">
            <div class="main">
                <div class="text-div">
                    <input type="text" class="input" placeholder="Texto de jlert">
                </div>
               
                
             
     



   

    <script>
            jlert.createAlert('icon', 'Usuario creado exitosamente' + contador, {
                bg: 'info',
                base: 'info',
                round: false,
                color: 'whitesmoke',
                positionIcon: 'right',
                icon: 'info',
                time: 3000,
                closeButton: false,
                position: 'top-right',
                firstElement: false,
                animation: { init: 'gum', end: 'gum', timeInit: 1000, timeEnd: 1000 },
                progressBar: false
            }).openJlert();
    </script>
 * bg : ['warning','wrong','info','done', otros colores por nombre o rgb, hexadecimal, rgba]
 * base: ['warning','wrong','info','done', otros colores por nombre o rgb, hexadecimal, rgba]
 * round: [true, false]
 * color: [cualquier color rgb, rgba, hex, nombre]
 * positionIcon: ['left', 'right']
 * icon ['wrong', 'warning', 'info', 'done', otra clase de fontawesome]
 * time [cualquier tiempo numerico en milisegundos]
 * closeButton: [true, false]
 * position: ['top-left', 'top-right', 'bottom-left', 'bottom-right', 'top-center', 'bottom-center']
 * firstElement: [true, false] indica si la ultima jlert se colocara en primer lugar
 * animation: [{init: [gum, fade], end: [gum], timeInit: ms, timeEnd: ms}]
 

</body>

</html>