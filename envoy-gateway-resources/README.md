# envoy-gateway-resources

**Title:** envoy-gateway-resources

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                               | Pattern | Type   | Deprecated | Definition | Title/Description                                                                                                                                                                                                                                   |
| -------------------------------------- | ------- | ------ | ---------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| - [accessLog](#accessLog )             | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [alternateNames](#alternateNames )   | No      | array  | No         | -          | -                                                                                                                                                                                                                                                   |
| - [autoscaling](#autoscaling )         | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [awsRegion](#awsRegion )             | No      | string | No         | -          | -                                                                                                                                                                                                                                                   |
| + [baseDomain](#baseDomain )           | No      | string | No         | -          | Base domain the gateway serves. The ApplicationSet injects this per cluster from the base-domain label, so an unlabelled cluster renders it empty rather than absent, which minLength catches and required would not.                               |
| - [envoyService](#envoyService )       | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [extraDns01Zones](#extraDns01Zones ) | No      | array  | No         | -          | Additional DNS zones the letsencrypt-prod-eg dns01 solver may answer for, on top of baseDomain. Use it when a stack serves a vanity host whose zone lives in the cluster account and http01 cannot reach the gateway, for example behind CloudFront |
| - [gatewayName](#gatewayName )         | No      | string | No         | -          | -                                                                                                                                                                                                                                                   |
| - [geoip](#geoip )                     | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [hsts](#hsts )                       | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [listenerSets](#listenerSets )       | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [proxyProtocol](#proxyProtocol )     | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [resources](#resources )             | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [serviceAccount](#serviceAccount )   | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |
| - [tlsPassthrough](#tlsPassthrough )   | No      | object | No         | -          | -                                                                                                                                                                                                                                                   |

## <a name="accessLog"></a>1. Property `envoy-gateway-resources > accessLog`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                       | Pattern | Type    | Deprecated | Definition | Title/Description |
| ---------------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [omitSuccessful](#accessLog_omitSuccessful ) | No      | boolean | No         | -          | -                 |

### <a name="accessLog_omitSuccessful"></a>1.1. Property `envoy-gateway-resources > accessLog > omitSuccessful`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

## <a name="alternateNames"></a>2. Property `envoy-gateway-resources > alternateNames`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | N/A                |

## <a name="autoscaling"></a>3. Property `envoy-gateway-resources > autoscaling`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                                                         | Pattern | Type    | Deprecated | Definition | Title/Description |
| -------------------------------------------------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [enabled](#autoscaling_enabled )                                               | No      | boolean | No         | -          | -                 |
| - [maxReplicas](#autoscaling_maxReplicas )                                       | No      | integer | No         | -          | -                 |
| - [minReplicas](#autoscaling_minReplicas )                                       | No      | integer | No         | -          | -                 |
| - [targetCPUUtilizationPercentage](#autoscaling_targetCPUUtilizationPercentage ) | No      | integer | No         | -          | -                 |

### <a name="autoscaling_enabled"></a>3.1. Property `envoy-gateway-resources > autoscaling > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="autoscaling_maxReplicas"></a>3.2. Property `envoy-gateway-resources > autoscaling > maxReplicas`

|              |           |
| ------------ | --------- |
| **Type**     | `integer` |
| **Required** | No        |

### <a name="autoscaling_minReplicas"></a>3.3. Property `envoy-gateway-resources > autoscaling > minReplicas`

|              |           |
| ------------ | --------- |
| **Type**     | `integer` |
| **Required** | No        |

### <a name="autoscaling_targetCPUUtilizationPercentage"></a>3.4. Property `envoy-gateway-resources > autoscaling > targetCPUUtilizationPercentage`

|              |           |
| ------------ | --------- |
| **Type**     | `integer` |
| **Required** | No        |

## <a name="awsRegion"></a>4. Property `envoy-gateway-resources > awsRegion`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="baseDomain"></a>5. Property `envoy-gateway-resources > baseDomain`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | Yes      |

**Description:** Base domain the gateway serves. The ApplicationSet injects this per cluster from the base-domain label, so an unlabelled cluster renders it empty rather than absent, which minLength catches and required would not.

| Restrictions   |   |
| -------------- | - |
| **Min length** | 1 |

## <a name="envoyService"></a>6. Property `envoy-gateway-resources > envoyService`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                      | Pattern | Type   | Deprecated | Definition | Title/Description |
| ----------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [type](#envoyService_type ) | No      | string | No         | -          | -                 |

### <a name="envoyService_type"></a>6.1. Property `envoy-gateway-resources > envoyService > type`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="extraDns01Zones"></a>7. Property `envoy-gateway-resources > extraDns01Zones`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

**Description:** Additional DNS zones the letsencrypt-prod-eg dns01 solver may answer for, on top of baseDomain. Use it when a stack serves a vanity host whose zone lives in the cluster account and http01 cannot reach the gateway, for example behind CloudFront

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | N/A                |

## <a name="gatewayName"></a>8. Property `envoy-gateway-resources > gatewayName`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="geoip"></a>9. Property `envoy-gateway-resources > geoip`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                               | Pattern | Type            | Deprecated | Definition | Title/Description |
| ------------------------------------------------------ | ------- | --------------- | ---------- | ---------- | ----------------- |
| - [blockedCountries](#geoip_blockedCountries )         | No      | array of string | No         | -          | -                 |
| - [blockedRegions](#geoip_blockedRegions )             | No      | object          | No         | -          | -                 |
| - [cityDatabaseS3Uri](#geoip_cityDatabaseS3Uri )       | No      | string          | No         | -          | -                 |
| - [countryDatabaseS3Uri](#geoip_countryDatabaseS3Uri ) | No      | string          | No         | -          | -                 |
| - [enabled](#geoip_enabled )                           | No      | boolean         | No         | -          | -                 |
| - [response](#geoip_response )                         | No      | object          | No         | -          | -                 |

### <a name="geoip_blockedCountries"></a>9.1. Property `envoy-gateway-resources > geoip > blockedCountries`

|              |                   |
| ------------ | ----------------- |
| **Type**     | `array of string` |
| **Required** | No                |

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | See below          |

| Each item of this array must be                         | Description |
| ------------------------------------------------------- | ----------- |
| [blockedCountries items](#geoip_blockedCountries_items) | -           |

#### <a name="geoip_blockedCountries_items"></a>9.1.1. envoy-gateway-resources > geoip > blockedCountries > blockedCountries items

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

### <a name="geoip_blockedRegions"></a>9.2. Property `envoy-gateway-resources > geoip > blockedRegions`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                          | Pattern | Type   | Deprecated | Definition | Title/Description |
| ------------------------------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [](#geoip_blockedRegions_additionalProperties ) | No      | object | No         | -          | -                 |

### <a name="geoip_cityDatabaseS3Uri"></a>9.3. Property `envoy-gateway-resources > geoip > cityDatabaseS3Uri`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

| Restrictions                      |                                                                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Must match regular expression** | ```^s3://[A-Za-z0-9._/-]+\.mmdb$``` [Test](https://regex101.com/?regex=%5Es3%3A%2F%2F%5BA-Za-z0-9._%2F-%5D%2B%5C.mmdb%24) |

### <a name="geoip_countryDatabaseS3Uri"></a>9.4. Property `envoy-gateway-resources > geoip > countryDatabaseS3Uri`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

| Restrictions                      |                                                                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Must match regular expression** | ```^s3://[A-Za-z0-9._/-]+\.mmdb$``` [Test](https://regex101.com/?regex=%5Es3%3A%2F%2F%5BA-Za-z0-9._%2F-%5D%2B%5C.mmdb%24) |

### <a name="geoip_enabled"></a>9.5. Property `envoy-gateway-resources > geoip > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="geoip_response"></a>9.6. Property `envoy-gateway-resources > geoip > response`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                      | Pattern | Type    | Deprecated | Definition | Title/Description |
| --------------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [body](#geoip_response_body )               | No      | string  | No         | -          | -                 |
| - [contentType](#geoip_response_contentType ) | No      | string  | No         | -          | -                 |
| - [status](#geoip_response_status )           | No      | integer | No         | -          | -                 |

#### <a name="geoip_response_body"></a>9.6.1. Property `envoy-gateway-resources > geoip > response > body`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

#### <a name="geoip_response_contentType"></a>9.6.2. Property `envoy-gateway-resources > geoip > response > contentType`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

#### <a name="geoip_response_status"></a>9.6.3. Property `envoy-gateway-resources > geoip > response > status`

|              |           |
| ------------ | --------- |
| **Type**     | `integer` |
| **Required** | No        |

| Restrictions |          |
| ------------ | -------- |
| **Minimum**  | &ge; 400 |
| **Maximum**  | &le; 599 |

## <a name="hsts"></a>10. Property `envoy-gateway-resources > hsts`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                    | Pattern | Type    | Deprecated | Definition | Title/Description |
| --------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [enabled](#hsts_enabled ) | No      | boolean | No         | -          | -                 |
| - [value](#hsts_value )     | No      | string  | No         | -          | -                 |

### <a name="hsts_enabled"></a>10.1. Property `envoy-gateway-resources > hsts > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="hsts_value"></a>10.2. Property `envoy-gateway-resources > hsts > value`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="listenerSets"></a>11. Property `envoy-gateway-resources > listenerSets`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                                | Pattern | Type    | Deprecated | Definition | Title/Description |
| ------------------------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [enabled](#listenerSets_enabled )                     | No      | boolean | No         | -          | -                 |
| - [from](#listenerSets_from )                           | No      | string  | No         | -          | -                 |
| - [namespaceSelector](#listenerSets_namespaceSelector ) | No      | object  | No         | -          | -                 |

### <a name="listenerSets_enabled"></a>11.1. Property `envoy-gateway-resources > listenerSets > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="listenerSets_from"></a>11.2. Property `envoy-gateway-resources > listenerSets > from`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

### <a name="listenerSets_namespaceSelector"></a>11.3. Property `envoy-gateway-resources > listenerSets > namespaceSelector`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

## <a name="proxyProtocol"></a>12. Property `envoy-gateway-resources > proxyProtocol`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                               | Pattern | Type    | Deprecated | Definition | Title/Description |
| -------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [enabled](#proxyProtocol_enabled )   | No      | boolean | No         | -          | -                 |
| - [optional](#proxyProtocol_optional ) | No      | boolean | No         | -          | -                 |

### <a name="proxyProtocol_enabled"></a>12.1. Property `envoy-gateway-resources > proxyProtocol > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="proxyProtocol_optional"></a>12.2. Property `envoy-gateway-resources > proxyProtocol > optional`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

## <a name="resources"></a>13. Property `envoy-gateway-resources > resources`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                           | Pattern | Type   | Deprecated | Definition | Title/Description |
| ---------------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [limits](#resources_limits )     | No      | object | No         | -          | -                 |
| - [requests](#resources_requests ) | No      | object | No         | -          | -                 |

### <a name="resources_limits"></a>13.1. Property `envoy-gateway-resources > resources > limits`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                              | Pattern | Type   | Deprecated | Definition | Title/Description |
| ------------------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [memory](#resources_limits_memory ) | No      | string | No         | -          | -                 |

#### <a name="resources_limits_memory"></a>13.1.1. Property `envoy-gateway-resources > resources > limits > memory`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

### <a name="resources_requests"></a>13.2. Property `envoy-gateway-resources > resources > requests`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                | Pattern | Type   | Deprecated | Definition | Title/Description |
| --------------------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [cpu](#resources_requests_cpu )       | No      | string | No         | -          | -                 |
| - [memory](#resources_requests_memory ) | No      | string | No         | -          | -                 |

#### <a name="resources_requests_cpu"></a>13.2.1. Property `envoy-gateway-resources > resources > requests > cpu`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

#### <a name="resources_requests_memory"></a>13.2.2. Property `envoy-gateway-resources > resources > requests > memory`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="serviceAccount"></a>14. Property `envoy-gateway-resources > serviceAccount`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                      | Pattern | Type   | Deprecated | Definition | Title/Description |
| --------------------------------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| - [annotations](#serviceAccount_annotations ) | No      | object | No         | -          | -                 |
| - [name](#serviceAccount_name )               | No      | string | No         | -          | -                 |

### <a name="serviceAccount_annotations"></a>14.1. Property `envoy-gateway-resources > serviceAccount > annotations`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

### <a name="serviceAccount_name"></a>14.2. Property `envoy-gateway-resources > serviceAccount > name`

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="tlsPassthrough"></a>15. Property `envoy-gateway-resources > tlsPassthrough`

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

| Property                                  | Pattern | Type    | Deprecated | Definition | Title/Description |
| ----------------------------------------- | ------- | ------- | ---------- | ---------- | ----------------- |
| - [enabled](#tlsPassthrough_enabled )     | No      | boolean | No         | -          | -                 |
| - [hostnames](#tlsPassthrough_hostnames ) | No      | array   | No         | -          | -                 |

### <a name="tlsPassthrough_enabled"></a>15.1. Property `envoy-gateway-resources > tlsPassthrough > enabled`

|              |           |
| ------------ | --------- |
| **Type**     | `boolean` |
| **Required** | No        |

### <a name="tlsPassthrough_hostnames"></a>15.2. Property `envoy-gateway-resources > tlsPassthrough > hostnames`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | N/A                |

----------------------------------------------------------------------------------------------------------------------------
