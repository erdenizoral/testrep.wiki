### h3 başlık

## h2 başlık

# h1 başlık

![çilek](https://w7.pngwing.com/pngs/239/953/png-transparent-strawberry-strawberries-fruit-summer-fresh-sweet-food-png-free-psd-cutout-thumbnail.png)

**asdasd**

_asdads_


`Core.Functions.CreateUseableItem(config.walkie_item, function(source, item)
    local newbattery = 100
    if config.walkie_battery then
        local player = QBCore.Functions.GetPlayer(source)
        local inv = 'content-' .. player.PlayerData.citizenid
        if item.metadata.battery == nil then
            if config.inventory == "core" then
                exports.core_inventory:updateMetadata(inv, item.id, {
                    battery = 100
                })
            end
            newbattery = 100
        else
            newbattery = item.metadata.battery - 1
            if newbattery <= 0 then
                newbattery = 0
            end
            if config.inventory == "core" then
                exports.core_inventory:updateMetadata(inv, item.id, {
                    battery = newbattery
                })
            end
        end
    end

    TriggerClientEvent("skz_radiostations:openradio", source, newbattery, item.id)

end)`

*  asdads
*  asdasd

1.  asd
1.  asd
1.  asd

> asd


***



