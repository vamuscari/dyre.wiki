

```go
package main

import (
	"database/sql"
	"fmt"
        _ "github.com/mattn/go-sqlite3"      // driver "sqlite3"
	_ "github.com/denisenkom/go-mssqldb" // driver "mssql"
	_ "github.com/jackc/pgx/v5/stdlib"   // driver "pgx"
	"github.com/vamuscari/dyre"
)

func sql_query(driver string, conn string, query string, re dyre.DyRe_Validated) ([][]interface{}, error) {

	db, err := sql.Open(driver, conn)
	if err != nil {
		return nil, err
	}
	defer db.Close()

	rows, err := db.Query(query)
	if err != nil {
		fmt.Printf("\nQuery Error: %v\nQuery:%v\n", err, query)

		return nil, err
	}

	var table [][]interface{}

	for rows.Next() {

		new_row := re.GenerateArray()

		err = rows.Scan(new_row...)
		if err != nil {
			fmt.Printf("\nScan Error: %v\n", err)
			return nil, err
		}
		table = append(table, new_row)
	}

	return table, nil
}

```