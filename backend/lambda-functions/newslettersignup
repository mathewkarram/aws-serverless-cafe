import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, QueryCommand } from "@aws-sdk/lib-dynamodb";
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const REGION = process.env.REGION;
const TABLE_NAME = process.env.TABLE_NAME;
const CATEGORY_INDEX = process.env.CATEGORY_INDEX;
const BUCKET_NAME = process.env.BUCKET_NAME;

const ddbClient = new DynamoDBClient({ region: REGION });
const docClient = DynamoDBDocumentClient.from(ddbClient);
const s3Client = new S3Client({ region: REGION });

export const handler = async (event) => {
  try {
    const categories = ["food", "drinks"];
    const result = {};

    for (const category of categories) {
      const data = await docClient.send(
        new QueryCommand({
          TableName: TABLE_NAME,
          IndexName: CATEGORY_INDEX,
          KeyConditionExpression: "category = :c",
          ExpressionAttributeValues: { ":c": category }
        })
      );

      const itemsWithUrls = await Promise.all(
        (data.Items || []).map(async (item) => {
          // Use the imageKey exactly as stored in DynamoDB
          const command = new GetObjectCommand({ Bucket: BUCKET_NAME, Key: item.imageKey });
          const signedUrl = await getSignedUrl(s3Client, command, { expiresIn: 3600 });

          return { ...item, imageUrl: signedUrl };
        })
      );

      result[category] = itemsWithUrls;
    }

    return {
      statusCode: 200,
      headers: { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" },
      body: JSON.stringify(result),
    };
  } catch (err) {
    console.error(err);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: "Failed to fetch menu items" }),
    };
  }
};
