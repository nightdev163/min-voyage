aboutn export const runtime = "nodejs";

	// app/api/telegram/webhook/route.ts
	export const runtime = "nodejs";
	export async function GET() {
	    debugger;
	
	    return Response.json({
	        randomNumber: Math.random(),
	    });
	}
|Runtime|特点|
|---|---|
|`nodejs`|完整 Node.js 环境，兼容性最好|
|`edge`|更轻量、更接近边缘节点，但 Node.js API 有限制|