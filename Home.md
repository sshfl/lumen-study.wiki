Welcome to the lumen-study wiki!

# interfaces

## Comment

    POST /op_infos/{op_info_id}/comments

## Parameters

|Name|Type|Description|
|----|:----|:----|
| content | string | **Required.** The comment text. |

## Response

	{
		"uid": 21,
		"op_info_id": "3",
		"content": "179",
		"updated_at": "2015-05-14 17:50:52",
		"created_at": "2015-05-14 17:50:52",
		"id": 18
	}

## Comments

    GET /op_infos/{op_info_id}/comments

## Response

	[
		{
			"id": 18,
			"uid": 21,
			"content": "179",
			"op_info_id": 3,
			"created_at": "2015-05-14 17:50:52",
			"user_name": "tmp-user",
			"user_avatar": null
		},
		{
			"id": 17,
			"uid": 21,
			"content": "179",
			"op_info_id": 3,
			"created_at": "2015-05-14 17:47:59",
			"user_name": "tmp-user",
			"user_avatar": null
		},
		{
			"id": 16,
			"uid": 21,
			"content": "777你好吗",
			"op_info_id": 3,
			"created_at": "2015-05-14 17:47:10",
			"user_name": "tmp-user",
			"user_avatar": null
		}
	]

##　Create a comment

    POST /ab/{ab_id}/comments

### Parameters

|Name|Type|Description|
|----|:----|:----|
| content | string | **Required.** The comment text. |

### Response

	{
		"uid": 32,
		"assignment_book_id": "1",
		"content": "aa",
		"updated_at": "2015-05-15 14:47:02",
		"created_at": "2015-05-15 14:47:02",
		"id": 17,
		"user_name": "safari",
		"user_avatar": "/statics/images/avatar/default.jpg"
	}