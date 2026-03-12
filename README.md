<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tactical Shooter Game</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Arial', sans-serif; background: #1a1a1a; color: #fff; overflow: hidden; }
        #renderCanvas { width: 100%; height: 100vh; display: block; }
        #hud { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; }
        .hud-top { position: absolute; top: 20px; left: 20px; background: rgba(0, 0, 0, 0.7); padding: 15px 20px; border: 2px solid #00ff00; border-radius: 5px; font-family: 'Courier New'; }
        .hud-top h3 { color: #00ff00; margin-bottom: 8px; font-size: 14px; }
        .hud-stat { margin: 5px 0; font-size: 12px; color: #00ff00; }
        .health-bar, .armor-bar, .ammo-bar { width: 150px; height: 8px; background: #333; border: 1px solid #00ff00; margin-top: 3px; }
        .health-fill { height: 100%; background: #ff0000; width: 100%; }
        .armor-fill { height: 100%; background: #0099ff; width: 100%; }
        .ammo-fill { height: 100%; background: #ffff00; width: 100%; }
        .hud-right { position: absolute; top: 20px; right: 20px; background: rgba(0, 0, 0, 0.7); padding: 15px 20px; border: 2px solid #00ff00; border-radius: 5px; font-family: 'Courier New'; text-align: right; }
        #radar { position: absolute; bottom: 20px; left: 20px; width: 150px; height: 150px; background: rgba(0, 0, 0, 0.9); border: 2px solid #00ff00; border-radius: 5px; }
        #crosshair { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 30px; height: 30px; pointer-events: none; }
        .crosshair-line { position: absolute; background: #00ff00; opacity: 0.7; }
        .crosshair-h { width: 10px; height: 2px; top: 50%; left: 50%; transform: translateX(-50%); }
        .crosshair-v { width: 2px; height: 10px; top: 50%; left: 50%; transform: translateY(-50%); }
        #menu { position: absolute; width: 100%; height: 100%; background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%); display: flex; justify-content: center; align-items: center; z-index: 1000; pointer-events: all; flex-direction: column; }
        #menu.hidden { display: none; }
        .menu-title { font-size: 48px; color: #00ff00; margin-bottom: 40px; font-family: 'Courier New'; text-shadow: 0 0 20px rgba(0, 255, 0, 0.5); }
        .menu-button { padding: 15px 40px; font-size: 18px; background: rgba(0, 255, 0, 0.1); border: 2px solid #00ff00; color: #00ff00; cursor: pointer; margin: 10px; border-radius: 5px; font-family: 'Courier New'; transition: all 0.3s ease; pointer-events: all; }
        .menu-button:hover { background: rgba(0, 255, 0, 0.3); box-shadow: 0 0 15px rgba(0, 255, 0, 0.6); }
        .menu-info { margin-top: 30px; max-width: 600px; color: #00ff00; text-align: center; font-size: 14px; font-family: 'Courier New'; }
        #gameOverScreen { position: absolute; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.95); display: none; justify-content: center; align-items: center; z-index: 999; pointer-events: all; flex-direction: column; }
        #gameOverScreen.show { display: flex; }
        .gameover-title { font-size: 48px; color: #ff0000; margin-bottom: 20px; font-family: 'Courier New'; text-shadow: 0 0 20px rgba(255, 0, 0, 0.5); }
        .gameover-title.success { color: #00ff00; text-shadow: 0 0 20px rgba(0, 255, 0, 0.5); }
        .gameover-stats { color: #00ff00; font-family: 'Courier New'; margin: 20px 0; text-align: center; }
        .gameover-stat { font-size: 18px; margin: 10px 0; }
    </style>
</head>
<body>
    <canvas id="renderCanvas"></canvas>
    <div id="hud">
        <div id="crosshair">
            <div class="crosshair-line crosshair-h"></div>
            <div class="crosshair-line crosshair-v"></div>
        </div>
        <div class="hud-top">
            <h3>TACTICAL SQUAD</h3>
            <div class="hud-stat">HEALTH: <span id="health">100</span>/100</div>
            <div class="health-bar"><div class="health-fill" id="healthFill" style="width: 100%"></div></div>
            <div class="hud-stat">ARMOR: <span id="armor">50</span>/50</div>
            <div class="armor-bar"><div class="armor-fill" id="armorFill" style="width: 100%"></div></div>
            <div class="hud-stat">AMMO: <span id="ammoLoaded">30</span>/<span id="ammoReserve">120</span></div>
            <div class="ammo-bar"><div class="ammo-fill" id="ammoFill" style="width: 100%"></div></div>
            <div class="hud-stat" style="margin-top: 15px;">SCORE: <span id="score">0</span></div>
            <div class="hud-stat">ENEMIES: <span id="enemiesLeft">5</span>/5</div>
        </div>
        <div class="hud-right">
            <h3>MISSION ALPHA</h3>
            <div class="objective" id="obj1">[ ] Eliminate Sector Threats</div>
            <div class="objective" id="obj2">[ ] Survive the Engagement</div>
        </div>
        <canvas id="radar" width="150" height="150"></canvas>
    </div>
    <div id="menu">
        <h1 class="menu-title">TACTICAL SHOOTER</h1>
        <button class="menu-button" onclick="startGame()">START MISSION</button>
        <button class="menu-button" onclick="alert('Difficulty: NORMAL\n\nFeatures:\n- 5 Enemy Targets\n- Limited Ammunition\n- Health System\n- Tactical Cover\n\nGood luck, soldier!')">INFO</button>
        <div class="menu-info">
            <strong>CONTROLS:</strong><br>
            W/A/S/D - Move | Mouse - Look Around | SPACE - Jump<br>
            CTRL - Crouch | LMB - Fire | R - Reload | ESC - Menu
        </div>
    </div>
    <div id="gameOverScreen">
        <h1 class="gameover-title" id="gameOverTitle">MISSION FAILED</h1>
        <div class="gameover-stats">
            <div class="gameover-stat">Enemies Eliminated: <span id="enemiesEliminated">0</span>/5</div>
            <div class="gameover-stat">Final Score: <span id="finalScore">0</span></div>
            <div class="gameover-stat">Time Survived: <span id="timeSurvived">0</span>s</div>
        </div>
        <button class="menu-button" onclick="location.reload()">RETURN TO MENU</button>
    </div>

    <script src="https://cdn.babylonjs.com/babylon.js"></script>
    <script>
        let engine, scene, camera, player, enemies = [], gameState = 'menu';
        let gameScore = 0, gameStartTime = 0;

        window.addEventListener('load', () => {
            const canvas = document.getElementById('renderCanvas');
            engine = new BABYLON.Engine(canvas, true);
            window.addEventListener('resize', () => engine.resize());
        });

        function startGame() {
            document.getElementById('menu').classList.add('hidden');
            gameState = 'playing';
            gameStartTime = Date.now();
            gameScore = 0;
            createScene();
            createPlayer();
            createEnemies();
            setupInput();
        }

        function createScene() {
            scene = new BABYLON.Scene(engine);
            scene.collisionsEnabled = true;
            scene.gravity = new BABYLON.Vector3(0, -0.9, 0);
            scene.ambientColor = new BABYLON.Color3(0.3, 0.3, 0.35);

            const light1 = new BABYLON.HemisphericLight('light1', new BABYLON.Vector3(0, 1, 0), scene);
            light1.intensity = 0.7;
            const light2 = new BABYLON.PointLight('light2', new BABYLON.Vector3(50, 50, 50), scene);
            light2.intensity = 0.5;
            light2.range = 200;

            const skybox = BABYLON.MeshBuilder.CreateBox('skybox', { size: 500 }, scene);
            const skyMat = new BABYLON.StandardMaterial('sky', scene);
            skyMat.emissiveColor = new BABYLON.Color3(0.4, 0.6, 0.8);
            skybox.material = skyMat;

            const ground = BABYLON.MeshBuilder.CreateGround('ground', { width: 200, height: 200 }, scene);
            const groundMat = new BABYLON.StandardMaterial('groundMat', scene);
            groundMat.diffuse = new BABYLON.Color3(0.2, 0.3, 0.2);
            ground.material = groundMat;
            ground.checkCollisions = true;

            createBuilding(new BABYLON.Vector3(-30, 0, -30), 15, 12, 20);
            createBuilding(new BABYLON.Vector3(30, 0, -30), 12, 12, 15);
            createBuilding(new BABYLON.Vector3(0, 0, 40), 20, 12, 12);
            createCoverBox(new BABYLON.Vector3(-20, 0, 20), 8, 8, 3);
            createCoverBox(new BABYLON.Vector3(20, 0, 20), 8, 8, 3);
            createCoverBox(new BABYLON.Vector3(0, 0, -50), 15, 8, 3);
        }

        function createBuilding(position, width, height, depth) {
            const building = BABYLON.MeshBuilder.CreateBox('building', { width, height, depth }, scene);
            building.position = position;
            const mat = new BABYLON.StandardMaterial('buildingMat', scene);
            mat.diffuse = new BABYLON.Color3(0.5, 0.5, 0.5);
            building.material = mat;
            building.checkCollisions = true;
        }

        function createCoverBox(position, width, height, depth) {
            const box = BABYLON.MeshBuilder.CreateBox('cover', { width, height, depth }, scene);
            box.position = position;
            const mat = new BABYLON.StandardMaterial('coverMat', scene);
            mat.diffuse = new BABYLON.Color3(0.6, 0.4, 0.2);
            box.material = mat;
            box.checkCollisions = true;
        }

        function createPlayer() {
            camera = new BABYLON.UniversalCamera('camera', new BABYLON.Vector3(0, 5, -80), scene);
            camera.attachControl(document.getElementById('renderCanvas'), true);
            camera.speed = 0;
            camera.inertia = 0.7;
            camera.angularSensibility = 1000;
            camera.checkCollisions = true;
            camera.ellipsoid = new BABYLON.Vector3(0.5, 0.9, 0.5);
            scene.activeCamera = camera;

            player = {
                health: 100, armor: 50, ammoLoaded: 30, ammoReserve: 120,
                crouching: false, lastFireTime: 0, fireRate: 100,
                takeDamage: function(amount) {
                    const armorAbsorb = Math.min(this.armor, amount * 0.6);
                    this.armor -= armorAbsorb;
                    this.health -= (amount - armorAbsorb);
                }
            };
        }

        function createEnemies() {
            const spawnPoints = [
                new BABYLON.Vector3(-30, 2, 20), new BABYLON.Vector3(30, 2, 20),
                new BABYLON.Vector3(0, 2, 45), new BABYLON.Vector3(-50, 2, -50),
                new BABYLON.Vector3(50, 2, 10)
            ];
            spawnPoints.forEach((pos, idx) => {
                const enemyMesh = BABYLON.MeshBuilder.CreateCapsule(`enemy${idx}`, { height: 1.8, radius: 0.3 }, scene);
                enemyMesh.position = pos;
                enemyMesh.checkCollisions = true;
                const mat = new BABYLON.StandardMaterial(`enemy${idx}_mat`, scene);
                mat.diffuse = new BABYLON.Color3(0.8, 0.2, 0.2);
                enemyMesh.material = mat;
                const enemy = {
                    mesh: enemyMesh, health: 50, alive: true, state: 'patrol',
                    targetPos: new BABYLON.Vector3((Math.random() - 0.5) * 100, pos.y, (Math.random() - 0.5) * 100),
                    lastShotTime: 0, shootInterval: 2000,
                    takeDamage: function(amount) {
                        this.health -= amount;
                        if (this.health <= 0) {
                            this.alive = false;
                            this.mesh.dispose();
                            gameScore += 50;
                            updateEnemyCount();
                        }
                    }
                };
                enemies.push(enemy);
            });
            updateEnemyCount();
        }

        function updateEnemyCount() {
            const aliveEnemies = enemies.filter(e => e.alive).length;
            document.getElementById('enemiesLeft').textContent = aliveEnemies;
            if (aliveEnemies === 0) missionComplete();
        }

        function setupInput() {
            const keys = {};
            window.addEventListener('keydown', (e) => {
                keys[e.key.toLowerCase()] = true;
                if (e.key === 'Escape') location.reload();
                if (e.key === 'r' || e.key === 'R') {
                    if (player.ammoReserve > 0) {
                        const neededAmmo = 30 - player.ammoLoaded;
                        const ammoToLoad = Math.min(neededAmmo, player.ammoReserve);
                        player.ammoLoaded += ammoToLoad;
                        player.ammoReserve -= ammoToLoad;
                    }
                }
            });
            window.addEventListener('keyup', (e) => { keys[e.key.toLowerCase()] = false; });
            window.addEventListener('click', () => { if (gameState === 'playing') fireWeapon(); });

            engine.runRenderLoop(() => {
                if (gameState === 'playing' && camera) {
                    const moveSpeed = keys['control'] ? 0.15 : 0.3;
                    if (keys['w']) camera.position.z += Math.cos(camera.rotation.y) * moveSpeed;
                    if (keys['s']) camera.position.z -= Math.cos(camera.rotation.y) * moveSpeed;
                    if (keys['d']) camera.position.x += Math.sin(camera.rotation.y) * moveSpeed;
                    if (keys['a']) camera.position.x -= Math.sin(camera.rotation.y) * moveSpeed;
                    if (keys[' ']) camera.position.y += 0.2;
                    updateEnemyAI();
                    updateHUD();
                    updateRadar();
                }
                if (scene) scene.render();
            });
        }

        function fireWeapon() {
            const now = Date.now();
            if (now - player.lastFireTime < player.fireRate || player.ammoLoaded <= 0) return;
            player.lastFireTime = now;
            player.ammoLoaded--;

            const origin = camera.position;
            const direction = BABYLON.Vector3.Forward();
            const direction_world = BABYLON.Vector3.TransformCoordinates(
                direction, BABYLON.Matrix.RotationYawPitchRoll(camera.rotation.y, camera.rotation.x, camera.rotation.z)
            );
            const ray = new BABYLON.Ray(origin, direction_world, 300);
            const hit = scene.pickWithRay(ray, (mesh) => mesh.name.startsWith('enemy'));

            if (hit && hit.hit) {
                const enemyName = hit.mesh.name;
                const enemy = enemies.find(e => e.mesh.name === enemyName);
                if (enemy && enemy.alive) {
                    enemy.takeDamage(25);
                    gameScore += 10;
                }
            }
        }

        function updateEnemyAI() {
            enemies.forEach(enemy => {
                if (!enemy.alive) return;
                const playerPos = camera.position;
                const distanceToPlayer = BABYLON.Vector3.Distance(enemy.mesh.position, playerPos);

                if (distanceToPlayer < 60) enemy.state = 'chase';
                else if (enemy.state === 'chase' && distanceToPlayer > 80) enemy.state = 'patrol';

                if (enemy.state === 'patrol') {
                    const dir = enemy.targetPos.subtract(enemy.mesh.position);
                    if (dir.length() < 2) {
                        enemy.targetPos = new BABYLON.Vector3((Math.random() - 0.5) * 100, 2, (Math.random() - 0.5) * 100);
                    } else {
                        dir.normalize();
                        enemy.mesh.position.addInPlace(dir.scale(0.1));
                    }
                } else if (enemy.state === 'chase') {
                    const dir = playerPos.subtract(enemy.mesh.position);
                    dir.normalize();
                    enemy.mesh.position.addInPlace(dir.scale(0.15));

                    if (distanceToPlayer < 40) {
                        const now = Date.now();
                        if (now - enemy.lastShotTime > enemy.shootInterval) {
                            enemy.lastShotTime = now;
                            player.takeDamage(15);
                        }
                    }
                }
            });
        }

        function updateHUD() {
            document.getElementById('health').textContent = Math.max(0, Math.round(player.health));
            document.getElementById('armor').textContent = Math.max(0, Math.round(player.armor));
            document.getElementById('ammoLoaded').textContent = player.ammoLoaded;
            document.getElementById('ammoReserve').textContent = player.ammoReserve;
            document.getElementById('score').textContent = gameScore;
            document.getElementById('healthFill').style.width = Math.max(0, (player.health / 100) * 100) + '%';
            document.getElementById('armorFill').style.width = Math.max(0, (player.armor / 50) * 100) + '%';
            document.getElementById('ammoFill').style.width = (player.ammoLoaded / 30) * 100 + '%';
            if (player.health <= 0) missionFailed();
        }

        function updateRadar() {
            const canvas = document.getElementById('radar');
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = 'rgba(0, 0, 0, 0.8)';
            ctx.fillRect(0, 0, 150, 150);
            ctx.strokeStyle = '#00ff00';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(75, 75, 73, 0, Math.PI * 2);
            ctx.stroke();
            ctx.fillStyle = '#00ff00';
            ctx.beginPath();
            ctx.arc(75, 75, 4, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = '#ff0000';
            enemies.forEach(enemy => {
                if (enemy.alive) {
                    const dx = (enemy.mesh.position.x - camera.position.x) * 0.5;
                    const dy = (enemy.mesh.position.z - camera.position.z) * 0.5;
                    const x = 75 + dx;
                    const y = 75 + dy;
                    if (x > 0 && x < 150 && y > 0 && y < 150) {
                        ctx.beginPath();
                        ctx.arc(x, y, 3, 0, Math.PI * 2);
                        ctx.fill();
                    }
                }
            });
        }

        function missionComplete() {
            gameState = 'gameOver';
            const timeSurvived = Math.round((Date.now() - gameStartTime) / 1000);
            document.getElementById('gameOverScreen').classList.add('show');
            document.getElementById('gameOverTitle').textContent = 'MISSION COMPLETE';
            document.getElementById('gameOverTitle').classList.add('success');
            document.getElementById('enemiesEliminated').textContent = 5;
            document.getElementById('finalScore').textContent = gameScore;
            document.getElementById('timeSurvived').textContent = timeSurvived;
        }

        function missionFailed() {
            gameState = 'gameOver';
            const aliveEnemies = enemies.filter(e => e.alive).length;
            const timeSurvived = Math.round((Date.now() - gameStartTime) / 1000);
            document.getElementById('gameOverScreen').classList.add('show');
            document.getElementById('enemiesEliminated').textContent = 5 - aliveEnemies;
            document.getElementById('finalScore').textContent = gameScore;
            document.getElementById('timeSurvived').textContent = timeSurvived;
        }
    </script>
</body>
</html>
