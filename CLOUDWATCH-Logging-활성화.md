`main.ts`

`// import CloudWatchTransport from 'winston-cloudwatch';`

```typescript
// new CloudWatchTransport({
        //   name: 'Cloudwatch Logs',
        //   level: 'debug',
        //   logGroupName: COMMON_UTIL.isProduction ? 'production' : 'development',
        //   logStreamName: '###',
        //   awsAccessKeyId: '###',
        //   awsSecretKey: '###',
        //   awsRegion: 'ap-northeast-2',
        // eslint-disable-next-line max-len
        //   messageFormatter: (item) => (`${item.level}:  ${item.message} ${JSON.stringify(item.meta)}`),
        // }),
```

해당부분 주석 제거 및 액세스 코드 / 시크릿 코드 적용 / steramName 입력