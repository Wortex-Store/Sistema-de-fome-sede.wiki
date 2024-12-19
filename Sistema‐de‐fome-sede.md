# Sistema de fome & sede

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de fome & sede!**


### wortex_fomesede

```lua

-- Apenas server-side

exports['wortex_fomesede']:setNecessity( player, necessity, value ) -- setar o valor de uma necessidade no player, value deve ser sempre numerico, necessity só podera ser 'fome' ou 'sede';


-- Exemplo de uso:

addCommandHandler('kit', function (player, _, type_, value)
    if type_ ~= 'fome' or type_ ~= 'sede' then return end
    if not tonumber(value) or tonumber(value) < 0 then return end
    exports['wortex_fomesede']:setNecessity( player, type_, value )
end)
```

