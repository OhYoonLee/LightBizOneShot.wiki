현재 소스에서는 운영 DB와 connect이 되어 있기 때문에
사내에서 사용하는 DB로 변경 해야 합니다.

Project 솔루션 탐색기에서 제일 하단쪽에 보시면 EntityTestConsole 바로 위에
Web.config가 있을 것입니다(View쪽에도 Web.config가 있으니 유의)

거기에서 22 Line쯤에 있는

<connectionString>
</connectionString>

부분을 기존에 있던것을 주석 처리하고 아래의 소스를 추가하시면 됩니다.
각각 add name에 < /> 추가

`
<add name="WebDbContext" providerName="System.Data.SqlClient" connectionString="Data Source=221.144.139.21,22214;Password=Sb11011101;Persist Security Info=True;User ID=sa;Initial Catalog=BIZONESHOT_LIGHT;" />
`


`
<add name="DareDbContext" providerName="System.Data.SqlClient" connectionString="Data Source=221.144.139.21,22214;Password=Sb11011101;Persist Security Info=True;User ID=sa;Initial Catalog=SMARTE;" />
`






