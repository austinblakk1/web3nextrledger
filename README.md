# Web3Nextrledger website starter

This is a deployable Vite + Supabase starter, not a finished wallet product.

## Configure Supabase
1. Open `src/config.js`.
2. Set `SUPABASE_URL` to your Supabase Project URL.
3. Set `SUPABASE_PUBLISHABLE_KEY` to the Supabase Publishable key.
4. Never use a Supabase secret or service_role key in this frontend.

## Run locally
- `npm install`
- `npm run dev`

## Deploy
Import this repository into Vercel and use the Vite framework preset. Add environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` if you prefer not to edit `src/config.js`.

## Important limitations
The eight dashboard options are placeholders. Live balances, market prices, wallet connection, transfers, deposits, purchases, staking, mining, stocks and MedBed services are not integrated. A real wallet connection must use a reputable connection protocol and every transaction must be clearly shown and approved by the user in their wallet. Never collect recovery phrases or private keys.
