# # PromotionSetupRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workflow_schedule_id** | **int** |  |
**client_id** | **int** |  |
**campaign_id** | **int** |  | [optional]
**domain** | **string** |  |
**frontend_domain** | **string** | Domínio público da promoção, onde a API publica o frontend no Cloudflare Pages (o domain continua sendo o do sistema legado, no cPanel). Precisa ser diferente do domain. Omitido &#x3D; setup sem frontend. | [optional]
**cpanel_username** | **string** |  |
**cpanel_ip** | **string** |  |
**cpanel_password** | **string** |  |
**db** | [**\IdpluggerPromotionAdmin\Model\PromotionSetupRequestDb**](PromotionSetupRequestDb.md) |  |
**monitor_url** | **string** |  | [optional]
**callback_url** | **string** |  |
**callback_token** | **string** |  |
**cpanel_ssh_port** | **int** | Porta SSH do servidor cPanel (padrão: 22200) | [optional]
**admin_users** | [**\IdpluggerPromotionAdmin\Model\PromotionSetupRequestAdminUsersInner[]**](PromotionSetupRequestAdminUsersInner.md) | Usuários do workflow a cadastrar como root na plataforma. Se omitido ou vazio, nenhum usuário é criado. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
