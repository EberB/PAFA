# Seguridad · Perfil sobre FAPI 2.0

PAFA adopta **FAPI 2.0** como perfil base de seguridad para las interfaces HTTP entre participantes. PAFA no compite con FAPI ni redefine sus primitivas criptográficas: fija únicamente las opciones y extensiones necesarias para el ecosistema argentino.

## Línea base adoptada de FAPI 2.0

- **Canal autenticado mutuamente (mTLS, RFC 8705):** autenticación mutua entre extremos en comunicaciones servidor a servidor.
- **Atadura de tokens al cliente (sender-constrained tokens):** según FAPI 2.0 Security Profile, mediante mTLS (RFC 8705) o DPoP (RFC 9449).
- **Flujo de autorización:** OAuth 2.0 con PAR (RFC 9126) y PKCE (RFC 7636) en flujos con consentimiento del titular.
- **No repudio y firma de mensajes:** FAPI 2.0 Message Signing para el flujo de autorización; para el intercambio pull de la Com. «A» 8508, el Anexo contempla inicialización con validación de **JWT** (pasos 0 y 1 de 2.1–2.8).
- **Trazabilidad:** atribución verificable de cada solicitud a una entidad identificada y registro auditable ante disputas.

## Puntos abiertos

- `DECIDIR`: si las interfaces HTTP del perfil (`P2`, `S2`, `R1`, `R2`) admiten mTLS y DPoP o restringen a mTLS solamente.
- `DECIDIR`: estructura exacta de claims, algoritmos y vigencia del JWT de inicialización en `P2` (Anexo 2.1–2.8 de la Com. «A» 8508), a confirmar contra la IEP del BCRA.
- `DECIDIR`: uso de firma HTTP (RFC 9421) en llamadas a recursos y webhooks (`S2`, `R2`).
- `DECIDIR`: perfil mínimo del certificado X.509 (ubicación del CUIT en el DN, separación transporte/firma, requisitos de CAs y verificación OCSP/CRL).
- `VER`: requisitos de seguridad específicos que el BCRA publique para la IEP en CIMPRA (Com. «A» 8508, punto 6).
