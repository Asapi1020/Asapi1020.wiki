## トラブルシューティング
* useContextはページ遷移で再レンダリングされるので保持されない
  * ローカルストレージに保存するなど、別の手段を考えよう
* Hydration Error
  * 原因はサーバとクライアントでレンダリング内容が違うこと
  * useEffectによるclient判定を入れると解消される
    ```ts
    const [isClient, setIsClient] = useState(false);
    
    useEffect(() => {
        setIsClient(true);
    }, []);

    if (!isClient) {
	return null;
    }
    ```