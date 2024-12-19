# Sistema de stamina

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de cinto!**


### wortex_fomesede

```lua

-- Apenas server-side

exports['wortex_fomesede']:setNecessity( player, type_ value ) -- setar/remover necessidade em um player. (type_ deve ser 'fome' ou 'sede') (value deve ser um numero [Boolean value])

-- Exemplo de uso:

addCommandHandler('stm', function (player, cmd, type_, value) 
    if not type_ or (type_ ~= 'fome' and type ~= 'sede') then return end
    if not tonumber(value) or tonumber(value) < 0 then return end
    exports['wortex_fomesede']:setNecessity( player, type_, value )
end)
```

