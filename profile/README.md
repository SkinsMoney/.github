# SkinsMoney

[SkinsMoney](https://skinsmoney.gg) is a REST API for sites that work with CS2 skins. You can do two things with it:

- **Accept skin deposits.** A user sends CS2 skins from their Steam inventory and you get the USD value on your balance, plus a signed IPN callback. Guide: [CS2 skin deposit API](https://skinsmoney.gg/en/cs2-skin-deposit-api).
- **Buy skins through the API.** You pick an item, set a maximum price in USD, and our bot sends it to any Steam Trade URL. Guide: [CS2 skin buy API](https://skinsmoney.gg/en/cs2-skin-buy-api).

## Start here

- [Integration guide](https://skinsmoney.gg/en/integration): from account setup to the first deposit or purchase.
- [API reference](https://doc.skinsmoney.gg) and the [OpenAPI 3 spec](https://doc.skinsmoney.gg/openapi/openapi.yaml).
- [PHP SDK](https://github.com/SkinsMoney/SkinsMoney-API-php): `composer require skinsmoney/skinsmoney`.
- [TypeScript SDK](https://github.com/SkinsMoney/SkinsMoney-API-typescript): `npm install skinsmoney-typescript`.
- [Full API reference as one Markdown file](https://skinsmoney.gg/llms-full.txt), handy for AI coding assistants.

Access needs a partner account: [register here](https://skinsmoney.gg/en/partner/auth/register).
