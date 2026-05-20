graph TD
    %% Estilos de los Nodos %%
    classDef principal fill:#4F46E5,stroke:#312E81,stroke-width:2px,color:#FFF;
    classDef categoria fill:#F3F4F6,stroke:#9CA3AF,stroke-width:2px,color:#1F2937,font-weight:bold;
    classDef pasarela fill:#0284C7,stroke:#0369A1,stroke-width:2px,color:#FFF;
    classDef caracteristica fill:#10B981,stroke:#047857,stroke-width:1px,color:#FFF,font-style:italic;

    %% Nodo Principal %%
    StripeAlternative[Alternativas a Stripe <br> en Colombia]:::principal

    %% Categorías Principales %%
    Locales[1. Enfoque Local<br>Mercado Colombiano]:::categoria
    Regionales[2. Enfoque Regional<br>Expansión Latam]:::categoria
    SaaS[3. Especializadas en<br>Suscripciones y SaaS]:::categoria

    %% Conexiones Principales %%
    StripeAlternative --> Locales
    StripeAlternative --> Regionales
    StripeAlternative --> SaaS

    %% Pasarelas Locales %%
    Locales --> Wompi[Wompi]:::pasarela
    Locales --> PayU[PayU Colombia]:::pasarela
    Locales --> ePayco[ePayco]:::pasarela

    %% Características Wompi %%
    Wompi --> W1(Respaldo Bancolombia):::caracteristica
    Wompi --> W2(Integración nativa con Nequi):::caracteristica
    Wompi --> W3(API moderna tipo Stripe):::caracteristica

    %% Características PayU %%
    PayU --> P1(Potente sistema antifraude):::caracteristica
    PayU --> P2(Ideal para altos volúmenes):::caracteristica
    PayU --> P3(Recaudo físico: Efecty/SuRed):::caracteristica

    %% Características ePayco %%
    ePayco --> E1(Modelo agregador o convenios):::caracteristica
    ePayco --> E2(Herramientas: Split de pagos):::caracteristica
    ePayco --> E3(Flexibilidad para Pymes):::caracteristica

    %% Pasarelas Regionales %%
    Regionales --> MercadoPago[Mercado Pago]:::pasarela
    MercadoPago --> M1(Presencia en toda la región):::caracteristica
    MercadoPago --> M2(Confianza de marca / Billetera):::caracteristica
    MercadoPago --> M3(Tasas variables según retiro):::caracteristica

    %% Pasarelas SaaS %%
    SaaS --> Rebill[Rebill]:::pasarela
    Rebill --> R1(Lógica compleja de suscripciones):::caracteristica
    Rebill --> R2(Recuperación de cobros fallidos):::caracteristica
    Rebill --> R3(Se conecta a pasarelas locales):::caracteristica