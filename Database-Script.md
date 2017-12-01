`-- phpMyAdmin SQL Dump
-- version 4.7.0
-- https://www.phpmyadmin.net/
--
-- Φιλοξενητής: 127.0.0.1
-- Χρόνος δημιουργίας: 01 Δεκ 2017 στις 22:27:09
-- Έκδοση διακομιστή: 10.1.25-MariaDB
-- Έκδοση PHP: 7.1.7

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Βάση δεδομένων: `discountfindertesting`
--

DELIMITER $$
--
-- Διαδικασίες
--
CREATE DEFINER=`root`@`localhost` PROCEDURE `getMatchedDiscounts` (IN `userId` INT UNSIGNED)  NO SQL
SELECT discounts.id, discounts.shopId, discounts.category, discounts.originalPrice, discounts.currentPrice, discounts.description, discounts.image FROM discounts INNER JOIN requesteddiscounts ON discounts.category = requesteddiscounts.category WHERE requesteddiscounts.userId = userId AND discounts.currentPrice <= requesteddiscounts.price$$

DELIMITER ;

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `category`
--

CREATE TABLE `category` (
  `id` int(11) NOT NULL,
  `title` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Άδειασμα δεδομένων του πίνακα `category`
--

INSERT INTO `category` (`id`, `title`) VALUES
(1, 'Computers'),
(2, 'Laptops'),
(3, 'Shoes');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `discounts`
--

CREATE TABLE `discounts` (
  `id` int(11) NOT NULL,
  `shopId` int(11) NOT NULL,
  `category` int(11) NOT NULL,
  `originalPrice` float NOT NULL,
  `currentPrice` float NOT NULL,
  `description` varchar(512) NOT NULL,
  `image` varchar(500) NOT NULL DEFAULT 'http://img.youtube.com/'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Άδειασμα δεδομένων του πίνακα `discounts`
--

INSERT INTO `discounts` (`id`, `shopId`, `category`, `originalPrice`, `currentPrice`, `description`, `image`) VALUES
(1, 1, 1, 200, 50, 'someDesc', 'http://img.youtube.com/');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `migrations`
--

CREATE TABLE `migrations` (
  `id` int(10) UNSIGNED NOT NULL,
  `migration` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `batch` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `oauth_access_tokens`
--

CREATE TABLE `oauth_access_tokens` (
  `id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `user_id` int(11) DEFAULT NULL,
  `client_id` int(11) NOT NULL,
  `name` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `scopes` text COLLATE utf8_unicode_ci,
  `revoked` tinyint(1) NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  `expires_at` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Άδειασμα δεδομένων του πίνακα `oauth_access_tokens`
--

INSERT INTO `oauth_access_tokens` (`id`, `user_id`, `client_id`, `name`, `scopes`, `revoked`, `created_at`, `updated_at`, `expires_at`) VALUES
('0007eae7784e961f260f59b043d5e7556cf66802f109454824d46777a0d6c99d086ad8b6d6258eb5', 3, 2, NULL, '[\"*\"]', 1, '2017-12-01 17:04:01', '2017-12-01 17:04:01', '2017-12-01 21:04:01'),
('0139f6cabb16487c5baefb29f9f31626c1437230485210a62349aa081377baf691f01e19160b0c91', 5, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:01:09', '2017-12-01 19:01:09', '2017-12-01 23:01:09'),
('072956d836310296436f8b683c72c76cf93be6bc59cfdff748930ed7d9175326e881353687671fc9', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:11:11', '2017-12-01 19:11:11', '2017-12-01 23:11:11'),
('08879c376b3372581476de4ad35bcf3cee27e4a0c6722daf7c8c56171c66b6debc97cbe3aa01e12b', 10, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:22:06', '2017-12-01 19:22:06', '2017-12-01 23:22:06'),
('0d23ebc53374fb728c46d1dde498b6cbb10950dd13b364d2d5e3afc8e35f3ae6cbc067c3712b0313', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:01:30', '2017-12-01 19:01:30', '2017-12-01 23:01:30'),
('117b74fee78c8a39c8fc2905afaff8a0738ebb9d0a9c0f77f50592b4cdb1cb0bbabb14f584d34ceb', 9, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:11:04', '2017-12-01 19:11:04', '2017-12-01 23:11:04'),
('123d95ffeb28c55af03786624f7a459ac0bf7c5a598bc3eefa9ade7f7888bb129436df5739d945a8', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:10:18', '2017-12-01 19:10:18', '2017-12-01 23:10:18'),
('1822a2a8def275424ad6f4437f59b5cf0846d10dea9a825a49b98d38fc4a9de623f032d275724d4c', 5, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:01:13', '2017-12-01 19:01:13', '2017-12-01 23:01:13'),
('1f3d5efa2294564d92275f9127ae15b73594eedca6f24d17c1b85bf5bcd0251e93b90d934baa2116', 8, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:10:08', '2017-12-01 19:10:08', '2017-12-01 23:10:07'),
('2a95f321f695c108b060d3723945d914f1ba0152d1daaf98785ee2d27ca6bc524dea580649e1909a', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 17:06:00', '2017-12-01 17:06:00', '2017-12-01 21:06:00'),
('2e1ff6c3883b3c1a4bbb9e959650c593aff10dd111c4e0b8e20c7a4b1a7638dc835d8ec110d57cad', 6, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:01:26', '2017-12-01 19:01:26', '2017-12-01 23:01:26'),
('33dc30d7f26ee84e170baf8c983cc6e37c589cf12417eec1b295322794bc7ea8c594519998d23576', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 16:57:48', '2017-12-01 16:57:48', '2017-12-01 20:57:48'),
('3b83d7787f3b162b21165afa3717e0ef3b2b7a4b236c0d6a32650399d30e15d120d963c7866b9679', 7, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:02:03', '2017-12-01 19:02:03', '2017-12-01 23:02:03'),
('3dec6c9f49fee45802a39c601b47fa30e69bcbf08c6df5ff59c7b1f26b05f07cc936baa55c0f099a', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:22:15', '2017-12-01 19:22:15', '2017-12-01 23:22:14'),
('4547f8992926bf7f8c6ae56c5b145bfe7d0b66b959a50c694813857a275aa94ed5b6fbed5cfa35f4', 3, 2, NULL, '[\"*\"]', 0, '2017-12-01 17:03:59', '2017-12-01 17:03:59', '2017-12-01 21:03:59'),
('47a083a976e38fe6102e4d95e73a4f839da79c2a5fb0cc0c380469eb3dddcba12f5048fa4f5a0800', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:22:23', '2017-12-01 19:22:23', '2017-12-01 23:22:23'),
('4a6e707b5390e66c675df8d7b4f2a42e801f02015f5c80ddb611fb9620d3190be69939aa2b69a2f1', 3, 2, NULL, '[\"*\"]', 1, '2017-12-01 17:04:02', '2017-12-01 17:04:02', '2017-12-01 21:04:02'),
('58535200fdcf6cd571fdfd20058e9274120255a34c0ed223ab91e6b70baa17a3b9bce8c3d267e20b', 8, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:10:10', '2017-12-01 19:10:10', '2017-12-01 23:10:10'),
('5944782abed94a73472c3eccd1c77cfa9353c8b25c557eb4cedccbbc816f08f06d96d44aa0ad2b82', 9, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:11:01', '2017-12-01 19:11:01', '2017-12-01 23:11:01'),
('5ccc87fb0b02923c2b980657608973b88fa89658e867893f169279718d4635fe9667c9749a4e9e08', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 17:04:05', '2017-12-01 17:04:05', '2017-12-01 21:04:05'),
('5eb9507e575ee47ea38eef2289648b4bac49e6f6078903d6e4a3f4474c6193bccece87d78f7b5a58', 6, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:01:25', '2017-12-01 19:01:25', '2017-12-01 23:01:25'),
('5ee41af82291bd3e3b43520a59fa2706bc42dfdcbd12013c644f505209da3cde5db3ebe7abef8d52', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:01:15', '2017-12-01 19:01:15', '2017-12-01 23:01:15'),
('6158cd38ed6016023e342ea84a96e944907e2e3188cda5bd6ee74c363878360809f3ce77d3a7440c', 9, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:11:02', '2017-12-01 19:11:02', '2017-12-01 23:11:02'),
('671900999c0792920e205869f878011184db64799d661d2406769ebfc1e779b6740b9f1cc32e1550', 4, 2, NULL, '[\"*\"]', 1, '2017-12-01 17:05:58', '2017-12-01 17:05:58', '2017-12-01 21:05:58'),
('6d4f618eda3d2454e481f5049d813b9fe22c6c13515eb0647f618f3205534436021363da890162b3', 10, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:22:08', '2017-12-01 19:22:08', '2017-12-01 23:22:08'),
('78386c793e41952ff7834ca2e7f268e303c34436b670a3eadde11715ab5e8aff0befe9e4351be239', 7, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:02:02', '2017-12-01 19:02:02', '2017-12-01 23:02:01'),
('7b69d3fc6f0f32df8161347a1cd35a679505db869c320ecf11bb5e2eea61a730ad17438877f20d2d', 4, 2, NULL, '[\"*\"]', 0, '2017-12-01 17:05:55', '2017-12-01 17:05:55', '2017-12-01 21:05:54'),
('7f51b7b7c50a7354c7bd3035b2a18cfa1373f554cf7e94f8ae8e57458f6635936ff9d3efc7ed22a5', 5, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:01:11', '2017-12-01 19:01:11', '2017-12-01 23:01:11'),
('849dea334904299fd0fc1fa1c50336de33d1a5aff3d22766bd7f469ea78a4be77bcedb505237f3e4', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:02:07', '2017-12-01 19:02:07', '2017-12-01 23:02:07'),
('8509040ca33ec11b3d6afa7fde6e4f1c633900abfddd1a51da529f08978b2939fac47581ca98d76e', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 16:56:52', '2017-12-01 16:56:52', '2017-12-01 20:56:52'),
('8cf42a365a94393e501bb3a1a74815e4d1f6e5936c9bec84a2d6bb4234e2034b5c682ad5e083f3a2', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 17:04:10', '2017-12-01 17:04:10', '2017-12-01 21:04:10'),
('9272d70be9b4bde5d302243bc8719642c335223066610dbc8ec7e22caa0a68eccf6296e7687aae76', 2, 2, NULL, '[\"*\"]', 0, '2017-12-01 16:57:39', '2017-12-01 16:57:39', '2017-12-01 20:57:39'),
('a4132bda9ba4313727c884f33d5b0c6c22388c199f43d481ab8c00ee1e8e7f333bef51b42193d3e0', 6, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:01:24', '2017-12-01 19:01:24', '2017-12-01 23:01:23'),
('a92d939666b49ef8d915a10cd4bca3d4e0b319b7da7f8e8bafb8e160a3303cb10f7149a0da3676a3', 7, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:02:04', '2017-12-01 19:02:04', '2017-12-01 23:02:04'),
('bce4c51c86ca244f19b1dd98a174107938ff69c5ec5f673b7a68bb9b66766e754efe7c2b3bbd8d98', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:10:13', '2017-12-01 19:10:13', '2017-12-01 23:10:13'),
('bd2e09d55767a2704b648d9e1f33c2b596e837f5598adbaa90b213645b0756691bd341d9d8b6e1ec', 4, 2, NULL, '[\"*\"]', 1, '2017-12-01 17:05:56', '2017-12-01 17:05:56', '2017-12-01 21:05:56'),
('dc5e1eba7246c8e20ebdb0b228fc5a8b54d57d6434ac2dd29b8d769f04abfab4ff4281250b199795', 8, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:10:09', '2017-12-01 19:10:09', '2017-12-01 23:10:09'),
('e845ccdbc7ef9e70c8a75d09b60219afb38fb6955ac2e169ab508f6097129ac11094cf5561b91284', 1, 2, NULL, '[\"*\"]', 0, '2017-12-01 19:11:06', '2017-12-01 19:11:06', '2017-12-01 23:11:06'),
('e9e798aa031135790e1d99d5170a914b1bb445017b521a581b5b977cd65acb83a6b6846b7a53ef56', 10, 2, NULL, '[\"*\"]', 1, '2017-12-01 19:22:10', '2017-12-01 19:22:10', '2017-12-01 23:22:10');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `oauth_auth_codes`
--

CREATE TABLE `oauth_auth_codes` (
  `id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `user_id` int(11) NOT NULL,
  `client_id` int(11) NOT NULL,
  `scopes` text COLLATE utf8_unicode_ci,
  `revoked` tinyint(1) NOT NULL,
  `expires_at` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `oauth_clients`
--

CREATE TABLE `oauth_clients` (
  `id` int(10) UNSIGNED NOT NULL,
  `user_id` int(11) DEFAULT NULL,
  `name` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `secret` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `redirect` text COLLATE utf8_unicode_ci NOT NULL,
  `personal_access_client` tinyint(1) NOT NULL,
  `password_client` tinyint(1) NOT NULL,
  `revoked` tinyint(1) NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Άδειασμα δεδομένων του πίνακα `oauth_clients`
--

INSERT INTO `oauth_clients` (`id`, `user_id`, `name`, `secret`, `redirect`, `personal_access_client`, `password_client`, `revoked`, `created_at`, `updated_at`) VALUES
(1, NULL, 'Laravel Personal Access Client', 'r7oR8jnxCvunuudWMQr6VmFCDkr4UH6kHAHnSlto', 'http://localhost', 1, 0, 0, '2017-12-01 16:56:44', '2017-12-01 16:56:44'),
(2, NULL, 'Laravel Password Grant Client', 'KWYC2fw2hRDvnEeL7PyORVmbyJmL8LZtrlQowanP', 'http://localhost', 0, 1, 0, '2017-12-01 16:56:44', '2017-12-01 16:56:44');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `oauth_personal_access_clients`
--

CREATE TABLE `oauth_personal_access_clients` (
  `id` int(10) UNSIGNED NOT NULL,
  `client_id` int(11) NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Άδειασμα δεδομένων του πίνακα `oauth_personal_access_clients`
--

INSERT INTO `oauth_personal_access_clients` (`id`, `client_id`, `created_at`, `updated_at`) VALUES
(1, 1, '2017-12-01 16:56:44', '2017-12-01 16:56:44');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `oauth_refresh_tokens`
--

CREATE TABLE `oauth_refresh_tokens` (
  `id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `access_token_id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `revoked` tinyint(1) NOT NULL,
  `expires_at` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Άδειασμα δεδομένων του πίνακα `oauth_refresh_tokens`
--

INSERT INTO `oauth_refresh_tokens` (`id`, `access_token_id`, `revoked`, `expires_at`) VALUES
('001c58943412fed89b0bab414ff50e3e061190d0aa9912d96ff5c9c5780626570bfba7b5c44b0dcc', '2a95f321f695c108b060d3723945d914f1ba0152d1daaf98785ee2d27ca6bc524dea580649e1909a', 0, '2017-12-11 19:06:00'),
('17f522753612a58fcf4f47ab873e8527814993bb4b7d00d6c33d3c25ed18395cb3447b525ceeb27f', '0139f6cabb16487c5baefb29f9f31626c1437230485210a62349aa081377baf691f01e19160b0c91', 0, '2017-12-11 21:01:09'),
('1e4aecd9cbe29710df05eb0f4e32189534a77d01e0213cc5a764411a76b39f553bbcfa5ccd74409b', 'bd2e09d55767a2704b648d9e1f33c2b596e837f5598adbaa90b213645b0756691bd341d9d8b6e1ec', 1, '2017-12-11 19:05:56'),
('23b677df96707fe8e0fbb7e043235b3deb58c3053c1aa2ff38725792928fb6b510abc21cfa9f1c2a', '849dea334904299fd0fc1fa1c50336de33d1a5aff3d22766bd7f469ea78a4be77bcedb505237f3e4', 0, '2017-12-11 21:02:07'),
('27e1b33f49b381d11f4d754114f85b96bd658dd49cf0d520f63b05bd5567d0146caff2b517c534ce', '0d23ebc53374fb728c46d1dde498b6cbb10950dd13b364d2d5e3afc8e35f3ae6cbc067c3712b0313', 0, '2017-12-11 21:01:30'),
('3ea690408438b80f2deb36d8b8d41caf92bb881a723a680d8e3332e4d58d021f48c40e85db901652', '072956d836310296436f8b683c72c76cf93be6bc59cfdff748930ed7d9175326e881353687671fc9', 0, '2017-12-11 21:11:11'),
('407be197bd4d686c06690f49facc19338be68a152635d48e30ce378c34a7077767b4ca12dd2a3d21', '1f3d5efa2294564d92275f9127ae15b73594eedca6f24d17c1b85bf5bcd0251e93b90d934baa2116', 0, '2017-12-11 21:10:07'),
('427a3781a8afae9c7075a3ee41f95615053e267d2d107ec2d1f2ce4bd54a012130fd7ee5bd4f5061', 'a4132bda9ba4313727c884f33d5b0c6c22388c199f43d481ab8c00ee1e8e7f333bef51b42193d3e0', 0, '2017-12-11 21:01:23'),
('43154aa4c1b568d368b97caaadda469a8359bf9a288b4c75bcd43b366c63fa58ac40880f100fc4a8', '6158cd38ed6016023e342ea84a96e944907e2e3188cda5bd6ee74c363878360809f3ce77d3a7440c', 1, '2017-12-11 21:11:02'),
('48d6619aeb217a9af58f7d98f864a73f513f8eb26517947276dab3551c1722091bda294816e68c93', '9272d70be9b4bde5d302243bc8719642c335223066610dbc8ec7e22caa0a68eccf6296e7687aae76', 0, '2017-12-11 18:57:39'),
('4cca51dca20d8e9c6ac7d34e9c433026becfe3cde33616ee966c53729928002d368b6174a2ccfcb2', '5eb9507e575ee47ea38eef2289648b4bac49e6f6078903d6e4a3f4474c6193bccece87d78f7b5a58', 1, '2017-12-11 21:01:25'),
('536f6149d3a4a5e4c25b225834134d7a59ac67db7bc545320c882c75c9c4e82a0dc77d4389cd607b', 'bce4c51c86ca244f19b1dd98a174107938ff69c5ec5f673b7a68bb9b66766e754efe7c2b3bbd8d98', 0, '2017-12-11 21:10:13'),
('5cb5345d59816605ea351784ea49bf8fbf235bb0257ca5c6eaf7a722e623df97cdbec8f41ea13baf', '4547f8992926bf7f8c6ae56c5b145bfe7d0b66b959a50c694813857a275aa94ed5b6fbed5cfa35f4', 0, '2017-12-11 19:03:59'),
('708004ca12419e8333aab4239eb94b5f828514a09c2e4b556f3bc7f5cbe30add1398e9e0814a29df', '5ccc87fb0b02923c2b980657608973b88fa89658e867893f169279718d4635fe9667c9749a4e9e08', 0, '2017-12-11 19:04:05'),
('70a06214af5c800308b44bc1ae5cff191859980d376df140ba7a669406412c155e46ce3b8e79da3f', 'e845ccdbc7ef9e70c8a75d09b60219afb38fb6955ac2e169ab508f6097129ac11094cf5561b91284', 0, '2017-12-11 21:11:06'),
('75785cbcc6d5ff9769ce16757faab8458c44e34a96e2b846b6dcbbafdd5e80895e376e67c8b1eb4d', '08879c376b3372581476de4ad35bcf3cee27e4a0c6722daf7c8c56171c66b6debc97cbe3aa01e12b', 0, '2017-12-11 21:22:06'),
('75f3cb65560fb20baadfdaaed6c0389797fb112595dcfc9b47b2a28cce8d35eeba0aef20123ced3d', '1822a2a8def275424ad6f4437f59b5cf0846d10dea9a825a49b98d38fc4a9de623f032d275724d4c', 1, '2017-12-11 21:01:13'),
('81e3150299b1cec8b5a952007d6b0f7d3806e8fae58455bfc9414006b0e5e12581aae0be11a83684', '58535200fdcf6cd571fdfd20058e9274120255a34c0ed223ab91e6b70baa17a3b9bce8c3d267e20b', 1, '2017-12-11 21:10:10'),
('85351c032c685474ec73186b528cd6d813a4644eb671305fe47e03e3bdc5446838f205515820e023', '5944782abed94a73472c3eccd1c77cfa9353c8b25c557eb4cedccbbc816f08f06d96d44aa0ad2b82', 0, '2017-12-11 21:11:01'),
('88687aa69896b3fc5a502cf80a4c76e3b534b020f2ff886ae958b4f35e85a5bbda6e1180fa34422c', '8509040ca33ec11b3d6afa7fde6e4f1c633900abfddd1a51da529f08978b2939fac47581ca98d76e', 0, '2017-12-11 18:56:52'),
('8fae8d44dcc7e34ffe0ad15881038a5d483f47ca9cf0e4b0063bffd4d33c50db33fe81949c5bab47', '7f51b7b7c50a7354c7bd3035b2a18cfa1373f554cf7e94f8ae8e57458f6635936ff9d3efc7ed22a5', 1, '2017-12-11 21:01:11'),
('90c0d728f447a7d8992e68517c3e792954ba032e433ca0b8823d2b68d84618415c2ab0e87486b6c0', '123d95ffeb28c55af03786624f7a459ac0bf7c5a598bc3eefa9ade7f7888bb129436df5739d945a8', 0, '2017-12-11 21:10:18'),
('993bea3b0f552e88daaf206c72fe3ed8dfda79c64c6d0af91c708e5458e46618a47a3586d23bc3a6', '78386c793e41952ff7834ca2e7f268e303c34436b670a3eadde11715ab5e8aff0befe9e4351be239', 0, '2017-12-11 21:02:01'),
('a0bd917b57f6b05bef546fe86e2900fe71bfba628675c2b085ee42dd98856af3d3c23bcbf4364af5', 'e9e798aa031135790e1d99d5170a914b1bb445017b521a581b5b977cd65acb83a6b6846b7a53ef56', 1, '2017-12-11 21:22:10'),
('aa5746ade24d302a92f69a176158a4b19424292e0a6e8e026107a1baf5feb3c35137093d99058690', '8cf42a365a94393e501bb3a1a74815e4d1f6e5936c9bec84a2d6bb4234e2034b5c682ad5e083f3a2', 0, '2017-12-11 19:04:10'),
('ad82f3ffc054849fc05accd932b50965bcbd915a3084928ac84232a98aae52957f4e97c470132779', '4a6e707b5390e66c675df8d7b4f2a42e801f02015f5c80ddb611fb9620d3190be69939aa2b69a2f1', 1, '2017-12-11 19:04:02'),
('b2afcadf206f6d45793afbb255b954b35fbd5b93a659112ffa9ebe07cf3854efc47777caa2644dc7', '3b83d7787f3b162b21165afa3717e0ef3b2b7a4b236c0d6a32650399d30e15d120d963c7866b9679', 1, '2017-12-11 21:02:03'),
('bf33b063890f3fbb15f73bb40758a9a693fcc935308a1389056a4a5c6b760b49c0407b47d8959761', '7b69d3fc6f0f32df8161347a1cd35a679505db869c320ecf11bb5e2eea61a730ad17438877f20d2d', 0, '2017-12-11 19:05:54'),
('c06e008ed225584f3ff930e7332c46955c564bc3b5211ce419d50df8d85999824374d398bc9dc632', 'a92d939666b49ef8d915a10cd4bca3d4e0b319b7da7f8e8bafb8e160a3303cb10f7149a0da3676a3', 1, '2017-12-11 21:02:04'),
('c0f94b77c4d088d5050396ef278343e212ef1c9c6962bb0c1b8b4a1a41eca0a0a993506aab516b7e', '6d4f618eda3d2454e481f5049d813b9fe22c6c13515eb0647f618f3205534436021363da890162b3', 1, '2017-12-11 21:22:08'),
('c37437c5e27222d54aab669c43f7685c5e84b3357efba4afea5ab0f0e444c6ef44ef81ba16dc2705', '2e1ff6c3883b3c1a4bbb9e959650c593aff10dd111c4e0b8e20c7a4b1a7638dc835d8ec110d57cad', 1, '2017-12-11 21:01:26'),
('d13a8d6fa60740720f8ee244bb86425ea5c91101cb033bc80146bfd0f32ad91b2a5083e2ceaa0b26', 'dc5e1eba7246c8e20ebdb0b228fc5a8b54d57d6434ac2dd29b8d769f04abfab4ff4281250b199795', 1, '2017-12-11 21:10:09'),
('d3be2d408af2eaf7a512cee8c3ca73eeac7976d2e87dac0f88184d6abf885c24657b9c9f30d17e3c', '0007eae7784e961f260f59b043d5e7556cf66802f109454824d46777a0d6c99d086ad8b6d6258eb5', 1, '2017-12-11 19:04:01'),
('e40d6a030249da52a074b27d159bdb71743a268f16086e4d8639d3e88029e3abac80855a34233532', '117b74fee78c8a39c8fc2905afaff8a0738ebb9d0a9c0f77f50592b4cdb1cb0bbabb14f584d34ceb', 1, '2017-12-11 21:11:04'),
('eb4bcd185265f6713907f5d95f6b3121d9c78277e122b7867c8f5324ba365fc67e49d6289ca1d743', '33dc30d7f26ee84e170baf8c983cc6e37c589cf12417eec1b295322794bc7ea8c594519998d23576', 0, '2017-12-11 18:57:48'),
('f1d9b5cc5fe1f91cb47481668e57aaa50ccce6cc0d37406fd5f9eb5f336a3b87d6cbd20ff61c5374', '5ee41af82291bd3e3b43520a59fa2706bc42dfdcbd12013c644f505209da3cde5db3ebe7abef8d52', 0, '2017-12-11 21:01:15'),
('f9078810ceacb7f52d069dcf09a4bbac074f0952a0bb958311707507c8258547a7a936a74196f493', '47a083a976e38fe6102e4d95e73a4f839da79c2a5fb0cc0c380469eb3dddcba12f5048fa4f5a0800', 0, '2017-12-11 21:22:23'),
('fcdcf5e99d96bb56aa86bff7d0fa07859427c53720093d62d4e91d642d1aaafa48ebfb9ca40d59e0', '3dec6c9f49fee45802a39c601b47fa30e69bcbf08c6df5ff59c7b1f26b05f07cc936baa55c0f099a', 0, '2017-12-11 21:22:15'),
('ff6ed387204adf91ae43c0bbbfb072a2626f7bdede55ae8680f8734fd761c861a4b5a4c5fde3a091', '671900999c0792920e205869f878011184db64799d661d2406769ebfc1e779b6740b9f1cc32e1550', 1, '2017-12-11 19:05:58');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `password_resets`
--

CREATE TABLE `password_resets` (
  `email` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `token` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `requesteddiscounts`
--

CREATE TABLE `requesteddiscounts` (
  `id` int(11) NOT NULL,
  `userId` int(11) NOT NULL,
  `category` int(11) NOT NULL,
  `price` float NOT NULL,
  `tags` varchar(512) NOT NULL,
  `image` varchar(500) NOT NULL DEFAULT 'http://img.youtube.com/'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Άδειασμα δεδομένων του πίνακα `requesteddiscounts`
--

INSERT INTO `requesteddiscounts` (`id`, `userId`, `category`, `price`, `tags`, `image`) VALUES
(1, 1, 1, 100, 'someTags', 'http://img.youtube.com/');

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `shops`
--

CREATE TABLE `shops` (
  `id` int(11) NOT NULL,
  `ownerId` int(11) NOT NULL,
  `brandName` varchar(100) NOT NULL,
  `logPos` double NOT NULL,
  `latPos` double NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Άδειασμα δεδομένων του πίνακα `shops`
--

INSERT INTO `shops` (`id`, `ownerId`, `brandName`, `logPos`, `latPos`) VALUES
(1, 2, 'SomeShop', 11, 22);

-- --------------------------------------------------------

--
-- Δομή πίνακα για τον πίνακα `users`
--

CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `firstName` varchar(50) NOT NULL,
  `lastName` varchar(50) NOT NULL,
  `latPos` float DEFAULT NULL,
  `logPos` float DEFAULT NULL,
  `deviceToken` varchar(255) DEFAULT '',
  `eMail` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `passwordSalt` varchar(255) NOT NULL,
  `loginTries` int(11) NOT NULL DEFAULT '0',
  `status` enum('enabled','disabled','locked') NOT NULL DEFAULT 'enabled',
  `unlockDate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `lastLoginDate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `creationDate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Άδειασμα δεδομένων του πίνακα `users`
--

INSERT INTO `users` (`id`, `firstName`, `lastName`, `latPos`, `logPos`, `deviceToken`, `eMail`, `password`, `passwordSalt`, `loginTries`, `status`, `unlockDate`, `lastLoginDate`, `creationDate`) VALUES
(1, 'Testing', 'Tester', NULL, NULL, '', 'testing@local.host', '$2y$10$.xy7PpqGcVdWh3.CSUdr3uYA0/wDCadZbYklN4rMcSb309gMEiS7e', '1234567', 0, 'enabled', '2017-12-01 18:56:52', '2017-12-01 18:56:52', '2017-12-01 18:56:52'),
(2, 'Jordan', 'Kostelidis', NULL, NULL, '', 'jordankostelidis@ieee.org', '$2y$10$AorSfZZdsyz1UL6rNloDuujbX78k1kHY08M3HwewCiDSJWdT8rzdO', 'myPassword', 0, 'enabled', '2017-12-01 18:57:39', '2017-12-01 18:57:39', '2017-12-01 18:57:39');

--
-- Ευρετήρια για άχρηστους πίνακες
--

--
-- Ευρετήρια για πίνακα `category`
--
ALTER TABLE `category`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `title` (`title`) USING BTREE;

--
-- Ευρετήρια για πίνακα `discounts`
--
ALTER TABLE `discounts`
  ADD PRIMARY KEY (`id`),
  ADD KEY `shopId` (`shopId`),
  ADD KEY `category` (`category`);

--
-- Ευρετήρια για πίνακα `migrations`
--
ALTER TABLE `migrations`
  ADD PRIMARY KEY (`id`);

--
-- Ευρετήρια για πίνακα `oauth_access_tokens`
--
ALTER TABLE `oauth_access_tokens`
  ADD PRIMARY KEY (`id`),
  ADD KEY `oauth_access_tokens_user_id_index` (`user_id`);

--
-- Ευρετήρια για πίνακα `oauth_auth_codes`
--
ALTER TABLE `oauth_auth_codes`
  ADD PRIMARY KEY (`id`);

--
-- Ευρετήρια για πίνακα `oauth_clients`
--
ALTER TABLE `oauth_clients`
  ADD PRIMARY KEY (`id`),
  ADD KEY `oauth_clients_user_id_index` (`user_id`);

--
-- Ευρετήρια για πίνακα `oauth_personal_access_clients`
--
ALTER TABLE `oauth_personal_access_clients`
  ADD PRIMARY KEY (`id`),
  ADD KEY `oauth_personal_access_clients_client_id_index` (`client_id`);

--
-- Ευρετήρια για πίνακα `oauth_refresh_tokens`
--
ALTER TABLE `oauth_refresh_tokens`
  ADD PRIMARY KEY (`id`),
  ADD KEY `oauth_refresh_tokens_access_token_id_index` (`access_token_id`);

--
-- Ευρετήρια για πίνακα `password_resets`
--
ALTER TABLE `password_resets`
  ADD KEY `password_resets_email_index` (`email`);

--
-- Ευρετήρια για πίνακα `requesteddiscounts`
--
ALTER TABLE `requesteddiscounts`
  ADD PRIMARY KEY (`id`),
  ADD KEY `userId` (`userId`),
  ADD KEY `category` (`category`);

--
-- Ευρετήρια για πίνακα `shops`
--
ALTER TABLE `shops`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `brandName` (`brandName`),
  ADD KEY `ownerId` (`ownerId`);

--
-- Ευρετήρια για πίνακα `users`
--
ALTER TABLE `users`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT για άχρηστους πίνακες
--

--
-- AUTO_INCREMENT για πίνακα `category`
--
ALTER TABLE `category`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=28;
--
-- AUTO_INCREMENT για πίνακα `discounts`
--
ALTER TABLE `discounts`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;
--
-- AUTO_INCREMENT για πίνακα `migrations`
--
ALTER TABLE `migrations`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT για πίνακα `oauth_clients`
--
ALTER TABLE `oauth_clients`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
--
-- AUTO_INCREMENT για πίνακα `oauth_personal_access_clients`
--
ALTER TABLE `oauth_personal_access_clients`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;
--
-- AUTO_INCREMENT για πίνακα `requesteddiscounts`
--
ALTER TABLE `requesteddiscounts`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;
--
-- AUTO_INCREMENT για πίνακα `shops`
--
ALTER TABLE `shops`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;
--
-- AUTO_INCREMENT για πίνακα `users`
--
ALTER TABLE `users`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;
--
-- Περιορισμοί για άχρηστους πίνακες
--

--
-- Περιορισμοί για πίνακα `discounts`
--
ALTER TABLE `discounts`
  ADD CONSTRAINT `discounts_ibfk_1` FOREIGN KEY (`shopId`) REFERENCES `shops` (`id`) ON DELETE CASCADE,
  ADD CONSTRAINT `discounts_ibfk_2` FOREIGN KEY (`category`) REFERENCES `category` (`id`);

--
-- Περιορισμοί για πίνακα `requesteddiscounts`
--
ALTER TABLE `requesteddiscounts`
  ADD CONSTRAINT `requesteddiscounts_ibfk_1` FOREIGN KEY (`userId`) REFERENCES `users` (`id`) ON DELETE CASCADE,
  ADD CONSTRAINT `requesteddiscounts_ibfk_2` FOREIGN KEY (`category`) REFERENCES `category` (`id`);

--
-- Περιορισμοί για πίνακα `shops`
--
ALTER TABLE `shops`
  ADD CONSTRAINT `shops_ibfk_1` FOREIGN KEY (`ownerId`) REFERENCES `users` (`id`) ON DELETE CASCADE;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
`