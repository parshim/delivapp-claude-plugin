---
name: delivapp-delivery
description: Set up or change where and how a DelivApp restaurant delivers: delivery areas (a city, a neighbourhood, a radius or a drawn area), delivery fee, minimum order, delivery time, turning an area on or off. Use for "deliver to Herzliya for 25 ₪", "minimum order 100", "stop delivering to Ramat Gan", "add delivery to my area", "תגדיר משלוח להרצליה", "מינימום הזמנה", "אזורי משלוח".
---

# DelivApp: delivery areas

A depot's menu delivers to **delivery zones** (`menu.zones.list` on the depot's menu, scope `depotId`). Each zone
has an area, a fee (`menu.zone.price`), a minimum order (`menu.zone.minimum`), a maximum delivery time, and an
on/off switch.

## The area: prefer a ready-made region

Areas are best taken from the account's **regions**: real city and neighbourhood borders.

1. List the account's regions (`regions.list`). If the place is there, use it.
2. If not, find a template: `config_region_templates_at` with a point inside the place (the city centre's
   coordinates). Templates are named in the local language (Hebrew in Israel), smallest area first. Offer the one
   that matches what the merchant said: the whole city, or a neighbourhood.
3. Confirm, then `config_create_regions_from_templates` creates the region. Keep its id.
4. Draw a polygon (`regions.create`) only when no template fits, and only from coordinates the merchant gave or
   agreed to.

## Creating the zone

`menu.zone.create` with:
- `menu.zone.type` = **3** (reference: "use an existing region") and `menu.zone.data.reference` = the region id.
  **Always send the type with the region.** Without it the zone becomes the form's default polygon, a sample
  square that is not the merchant's area, and the region is dropped.
- `menu.zone.name` (the place's name, as the merchant calls it), `menu.zone.price`, `menu.zone.minimum`,
  `menu.zone.maxDeliveryTime` if they gave one, and `menu.zone.enabled`.
- A radius around the restaurant: type 1 with `menu.zone.data.circle` (centre and radius in km).

Read the action resource (`delivapp://config/actions/menu.zone.create`) for the exact inputs before the first
create.

## After creating: always verify

Read the zone back and check all of these before telling the merchant it works:
- the type is what you sent (3 for a region), and the zone points to the right region,
- the fee, minimum and on/off are as agreed.

If the answer listed anything under `ignored`, or a value reads back wrong, fix that zone with
`config_write_value` and read it again. Never create a second zone for the same place.

Shared zones of the account (set up centrally) appear in the same list. A branch can be attached to one
(`menu.zone.attached`) and may override its fee, minimum or time.

## Changes

- Fee, minimum, time, on/off: confirm, write the one value, read it back.
- "Stop delivering to X": turn the zone off. Delete it only when asked, and confirm by name.
- Several areas with the same terms: create them one by one and show a table of what was created and verified.

## Rules for every change

- Before the first change, name the account you are working in (`config_whoami`, its `restaurant`). If the
  merchant means another restaurant or account, use **delivapp-accounts**; never write with ids from another account.
- Confirm before writing, and read back after. Say "done" only for what you read back.
- Put the merchant's own words in `reason`.
