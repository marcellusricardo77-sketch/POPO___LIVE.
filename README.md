<!DOCTYPE html>
<html lang="ht">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dodo Store - Poppo Recharge</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;700&display=swap" rel="stylesheet">
</head>
<body style="background-color: #0b0b0b; color: #ffffff; font-family: 'Poppins', sans-serif; margin: 0; padding: 0; line-height: 1.6;">

    <!-- HEADER -->
    <header style="padding: 20px 5%; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #333333;">
        <div class="logo" style="font-size: 1.5rem; font-weight: bold; color: #ffd700;">💎 Dodo Store</div>
        <nav>
            <a href="http://store.Dodo.com" target="_blank" style="color: #ffffff; text-decoration: none; font-size: 0.9rem;">store.Dodo.com</a>
        </nav>
    </header>

    <!-- HERO SECTION -->
    <section class="hero" style="text-align: center; padding: 50px 20px;">
        <h1 style="font-size: 2.5rem; margin-bottom: 10px; color: #ffffff;">RECHAJE POPPO LIVE</h1>
        <p style="color: #cccccc;">Sèvis rapid, sekirize, ak pi bon pri sou mache a.</p>
    </section>

    <!-- KONTI PRENSIPAL -->
    <main class="container" style="max-width: 900px; margin: 0 auto; padding: 20px;">
        
        <!-- GRID KAT PRI YO -->
        <div class="grid-prices" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 40px;">
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>2,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">95 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>5,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">135 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>8,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">155 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>10,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">175 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>31,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">525 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>61,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">975 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>121,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">2,000 G</strong>
            </div>
            <div class="card" style="background: #1a1a1a; padding: 20px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333333;">
                <span>420,000 Coins</span> <strong style="color: #ffd700; font-size: 1.2rem;">6,500 G</strong>
            </div>
        </div>

        <!-- SEKSYON FÒMILÈ ENFOMASYON KLIYAN -->
        <div class="form-section" style="background: #1a1a1a; padding: 30px; border-radius: 10px; border: 1px solid #333333; margin-bottom: 40px;">
            <h2 style="color: #ffd700; margin-top: 0; margin-bottom: 20px; font-size: 1.5rem; text-align: center; border-bottom: 2px solid #ffd700; padding-bottom: 10px;">Fòmilè Enfòmasyon</h2>
            
            <form action="#" method="POST" style="display: flex; flex-direction: column; gap: 15px;">
                
                <!-- NON AK SIYATI -->
                <div style="display: flex; flex-direction: column; gap: 5px;">
                    <label style="font-weight: bold; color: #ffd700; font-size: 0.9rem;">Nom et Prénom (Non ak Siyati)</label>
                    <input type="text" placeholder="Ekri non ak siyati w la" required style="background: #0b0b0b; color: white; border: 1px solid #333333; padding: 12px; border-radius: 6px; font-family: 'Poppins', sans-serif; font-size: 1rem;">
                </div>

                <!-- DAT NESANS -->
                <div style="display: flex; flex-direction: column; gap: 5px;">
                    <label style="font-weight: bold; color: #ffd700; font-size: 0.9rem;">Date de naissance (Dat Nesans)</label>
                    <input type="date" required style="background: #0b0b0b; color: white; border: 1px solid #333333; padding: 12px; border-radius: 6px; font-family: 'Poppins', sans-serif; font-size: 1rem; color-scheme: dark;">
                </div>

                <!-- PEYI -->
                <div style="display: flex; flex-direction: column; gap: 5px;">
                    <label style="font-weight: bold; color: #ffd700; font-size: 0.9rem;">Pays (Peyi)</label>
                    <input type="text" placeholder="Egzanp: Ayiti" required style="background: #0b0b0b; color: white; border: 1px solid #333333; padding: 12px; border-radius: 6px; font-family: 'Poppins', sans-serif; font-size: 1rem;">
                </div>

                <!-- ADRÈS -->
                <div style="display: flex; flex-direction: column; gap: 5px;">
                    <label style="font-weight: bold; color: #ffd700; font-size: 0.9rem;">Adresse (Adrès)</label>
                    <input type="text" placeholder="Ekri adrès kote w rete a" required style="background: #0b0b0b; color: white; border: 1px solid #333333; padding: 12px; border-radius: 6px; font-family: 'Poppins', sans-serif; font-size: 1rem;">
                </div>

                <!-- OBJEKTIF NAN LAVI -->
                <div style="display: flex; flex-direction: column; gap: 5px;">
                    <label style="font-weight: bold; color: #ffd700; font-size: 0.9rem;">Objectif de vie (Objektif nan lavi)</label>
                    <textarea rows="4" placeholder="Ki objektif ou oubyen kisa w ta renmen reyalize..." required style="background: #0b0b0b; color: white; border: 1px solid #333333; padding: 12px; border-radius: 6px; font-family: 'Poppins', sans-serif; font-size: 1rem; resize: vertical;"></textarea>
                </div>

                <!-- BOUTON SOUMÈT FÒMILÈ A -->
                <button type="submit" style="background: #ffd700; color: #0b0b0b; border: none; padding: 14px; border-radius: 6px; font-weight: bold; font-size: 1.1rem; cursor: pointer; margin-top: 10px; font-family: 'Poppins', sans-serif; transition: 0.3s;">
                    Voye Enfòmasyon yo
                </button>

            </form>
        </div>

        <!-- BWAT METÒD PEMAN AN -->
        <div class="payment-methods" style="text-align: center; margin-bottom: 30px; padding: 20px; background: #111111; border-radius: 8px;">
            <h3 style="color: #ffd700; margin-bottom: 10px;">Metòd Peman yo</h3>
            <p style="color: #ffffff; margin: 0;">MonCash | NatCash | Binance | IzyWallet</p>
        </div>

        <!-- BOUTON WHATSAPP -->
        <div class="contact-section" style="text-align: center;">
            <a href="https://wa.me/50932015702" target="_blank" class="btn-whatsapp" style="display: inline-block; background-color: #25d366; color: white; padding: 15px 30px; text-decoration: none; border-radius: 50px; font-weight: bold; font-size: 1.1rem; min-width: 280px;">
                Kontakte m sou WhatsApp: 3201-5702
            </a>
        </div>
    </main>

    <!-- FOOTER -->
    <footer style="text-align: center; padding: 40px 20px; font-size: 0.8rem; color: #666666;">
        <p>&copy; 2026 Dodo Store - Tout dwa rezève</p>
    </footer>

</body>
</html>
