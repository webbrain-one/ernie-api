

# ERNIE-API

API de Wenxin Yiyan

## Disponibilidad

- La interfaz de Chat de Wenxin Qianfan está depurada y lista para su uso; requiere claves de aplicación empresarial para ser llamada.
- La interfaz del modelo grande Wenxin Ernie no ha sido verificada ni probada debido a la falta de una clave de acceso oficial.

## Dependencias
```go
import "github.com/google/go-querystring/query"
```

## Uso

```go
import "github.com/zjy282/ernie-api"
```
1. Obtener Token
    
```go
//Chat文心千帆
ctx := context.Background()
req := &OAuthTokenRequest{
    ClientID:     "client_id",
    ClientSecret: "client_secret",
}
response, err := CreateBCEOAuthToken(ctx, req)
//文心Ernie大模型
ctx := context.Background()
req := &OAuthTokenRequest{
    ClientID:     "client_id",
    ClientSecret: "client_secret",
}
response, err := CreateOAuthToken(ctx, req)
```

2. Llamar a la interfaz de Chat de Wenxin Qianfan

```go
client := NewClientWithConfig(DefaultBCEConfig("AccessToken"))
ctx := context.Background()
req := &ChatRequest{
    User: "test",
    Messages: []ChatRequestMessage{
        {Role: ChatRoleUser, Content: "介绍一下你自己"},
    },
}
response, err := client.CreateChat(ctx, req)
```

3. Llamar a la interfaz personalizada de Wenxin Yiyan

```go
client := NewClient("AccessToken")
ctx := context.Background()
req := &V3CustomizeRequest{
    Async:            1,
    Text:             "标题：芍药香氛的沐浴乳\\n文案：",
    MinDecLen:        32,
    SeqLen:           512,
    TopP:             0.9,
    TaskPrompt:       TaskPromptAdText,
    PenaltyScore:     1.2,
    IsUnidirectional: 0,
    TypeId:           1,
}

response, err := client.CreateV3Customize(ctx, req)
```

4. Llamar a la interfaz de obtención de resultados de Wenxin Yiyan

```go
client := NewClient("")
ctx := context.Background()
req := &V3CustomizeResultRequest{
    TaskId: 1,
}
response, err := client.GetV3CustomizeResult(ctx, req)
```

5. Llamar a la interfaz de generación de imágenes de Wenxin Yiyan

```go
client := NewClient("AccessToken")
ctx := context.Background()
req := &Txt2ImgRequest{
    Text:       "睡莲",
    Style:      StyleOilPainting,
    Resolution: ResolutionSquareChart,
    Num:        1,
    Image:      *multipart.FileHeader,
}
response, err := client.CreateTxt2Img(ctx, req)
```

6. Llamar a la interfaz de obtención de resultados de generación de imágenes de Wenxin Yiyan

```go
client := NewClient("")
ctx := context.Background()
req := &Txt2ImgResultRequest{
    TaskId: 1,
}
response, err := client.GetTxt2ImgResult(ctx, req)
```

## Notas

- Si tienes algún problema, por favor abre una discusión en los issues.
- Este repositorio es solo para fines de aprendizaje.
